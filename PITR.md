# General info 

Enabling/disabling of the PITR sampling is made via config value `pitr.enabled`.
```
$ pbm config --set=pitr.enabled=true
$ pbm config --set=pitr.enabled=false
```

Enabling PITR means some agent on each replicaset is going to save oplog chunks to the storage defined in the config. Detailed on the storage layout see [PITR: storage layout](https://github.com/percona/percona-backup-mongodb/wiki/PITR:-storage-layout). Each chunk, with some exceptions described below, captures about 10 min span of oplog events. In order for chunks to be useful for the restore, the chunk consequence should follow two restrictions:
1. The chunks chain should form a continuous timeline. Since any gap would violate the consistency of data changes.
2. The chunks chain should begin after some backup snapshot. Since the oplog is roughly speaking a log of events applied to some data. And during the restore we need to recover this data in the first place before replying the events and "moving" to the specified point in time.
3. The chunks timeline shouldn't be overlapped with any restore events. Since the restore is intruding the events timeline making it invalid - chunk couldn't continue its lineage to the snapshot anymore since the "snapshot data" was rewritten.

# Slicing (sampling)
On the start, each agent spawns a background process that constantly (each 15 sec) checking the `pitr.enabled` state and if it's "on" checks if any other node in the replicaset is doing the job (= there is a lock for PITR operation, and it is not stale). And if no one, the agent will try to acquire the lock for "PITR" operation and start slicing. If `pitr.enabled` is "off" it will send a cancellation signal to the slicing routine if it has any.

On starting the agent will first do a "catch up" - define the start point. The starting point is set to the last backup's timestamp, or the last PITR chunk's timestamp, whichever is the most recent. It also checks there is no restore intercepting the timeline since the last backup (to put it another way: there are no restores after the most recent backup).

Next, the slicing routine will be started. It runs an infinite loop which on each step blocks for 10 minutes and then gets oplog slice from the last point until now. It saves this last slice to the storage, adds chunk metadata to the `pbmPITRChunks` collection and updates the "last point". There are two ways to wake up the slicing process before the 10min timeout. The first way is to send a wake-up signal. In that case, again it will. The behaviour will be the same as with "scheduled wakeup". It's just a way not to wait up to 10 min. The second way is to send a cancellation signal (for example when PITR was switched off in the config). In that case, the routine will do the same - capture and save the oplog from the last point to now, but it exits after finishing this cycle. 

After slicing routine wakes up it checks if the agent still owns the lock. If the agent along with the Mongo node was separated from the cluster for quite a time its lock will become stale and some other node will acquire a new lock and continue slicing. But if separated node returns to the cluster we don't want to have more then one node doing the same job.

On each cycle before any action node also checks if it is yet any good for doing backups.

## Interaction with snapshot backups

Starting the snapshot backup we have coordinate it with the PITR slicer so the last will do the slice up to the snapshot start time, then "pause" slicing and resume it after snapshot backup is done.

On each agent the snapshot process does the following:
1. Sets a backup's intent so the PITR routine won't try to proceed, hence trying to acquire a lock.
2. Waits for pitrCheckPeriod * 1.1 to be sure PITR routine observed the state.
3. Removes PITR lock and wake up PITR backup process so it may finish its PITR-stuff (nothing gonna be done if no PITR process run by current agent)
4. Tries to acquire a backup's lock and move further with the backup
5. Regardless of the outcome of the steps above, it clears the backup's intent to unblock PITR routine before exit.

PITR slicer routine receiving a wake-up any other interrupt signal in turn does:
Checks if it still got a lock. And if no (remember a snapshot process will remove a PITR-lock and acquire its own):
- if there is another lock and it is the backup operation - wait for the backup to start, make the last slice up until backup StartTS and return;
- if there is no other lock, we have to wait for the snapshot backup - see above (snapshot cmd can delete PITR-lock but might not yet acquire the own one)
- if there another lock and that is PITR - return, probably the split happened and a new worker was elected
- any other case (including no lock) is the undefined behaviour - return instantly.

After the snapshot is finished all backups intents will be cleared along with the backup locks. So arbitrary PITR process will be able to acquire the PITR-lock and continue slicing from the snapshot's last captured event.

## Reliability
Basically all agents in any replicaset constantly check if PITR is on and if so, if any agent does the job and the lock isn't stale. If agent currently in charge of the operation or the lock is stale some agent will (re)start slicing.

## Consistency 
The PITR slicers won't maintain any coordination in order to achieve consistency between replicasets' chunks. Defining a proper point to recover to is lays on the restore process.

# Restore
Since any restore drastically changes the timeline there is no way to continue PITR slicing not having a snapshot after the restore.

In order to make any restore (point-in-time or snapshot), PITR should be turned off (`pbm config --set=pitr.enabled=false`). And to resume PITR after the restore snapshot should be made first (`pbm backup`). So we have the next consequence:
1. `pbm config --set=pitr.enabled=false`
2. `pbm restore ...`
3. `pbm backup`
4. `pbm config --set=pitr.enabled=true`

There is no "automation" on that matter so given operation should be done manually.

# Delete
Deletion of any snapshot will invalidate all PITR chunks that carry its lineage from it. So all such chunks will be deleted along with the snapshot regardless PITR is ON to not.

`pbm delete-backup --older-than ...`:
1. Delete all snapshots older than the given time.
2. Find the oldest snapshot.
3. Delete all PITR chunks which are made before the snapshot.

`pbm delete <backup-name>`
1. Delete given snapshot.
2. Delete all PITR chunks which are made after that snapshot until the next snapshot.

**If PITR is ON the most recent snapshot won't be deleted** 

# Listing
Listing example:
```
$ pbm list
Backup snapshots:
  2020-07-10T12:19:10Z
  2020-07-14T10:44:44Z
  2020-07-14T14:26:20Z
  2020-07-17T16:46:59Z
PITR <on>:
  2020-07-14T14:26:40 - 2020-07-16T17:27:26
  2020-07-17T16:47:20 - 2020-07-17T16:57:55
```

Regardless of PITR is ON or not, if there are some chunks PBM will display valid time ranges withing Point-In-Time Recovery could be made to. Obviously recovery can't be made to any the arbitrary point in time within the snapshot. Hence any snapshot will split PITR time ranges.

Since the timeline integrity guaranteed by the PITR slicing, we have to only to walk thru available chunks all replicaset and until the next chunks start time is equal to the previous end time we add them to the same range. Then replicaset ranges are being merged by overlapping ranges. So, for example, having next ranges:
- config `2020-07-14T14:26:38 - 2020-07-16T17:27:26`
- rs1 `2020-07-14T14:26:40 - 2020-07-16T17:27:30`
- rs2 `2020-07-14T14:26:39 - 2020-07-16T17:27:39`

we are going to have merged range `2020-07-14T14:26:40 - 2020-07-16T17:27:26`