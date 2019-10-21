Relevant code: cmd/pbm/main.go SendCmd(), pbm/backup.go Run(), NodeSuits(), pbm/cmd.go ListenCmd()

1. When `pbm-agent` processes are started they begin to listen/watch on _admin.pbmCmd_ in the replicaset with the PBM control collections (= configsvr replicaset if a cluster, otherwise the non-shared replicaset itself).
1. When `pbm backup` is executed the `pbm` CLI inserts a document with _{"cmd": "backup", "backup": { .... } }_ into _admin.pbmCmd_.
1. All `pbm-agent` process react to appearance of the new command document in _admin.pbmCmd_.
   1. The first step is to see if they are valid (as of v1.0 that is = in PRIMARY or SECONDARY status && replication lag < 21s)
   1. Second step is to AcquireLock(), which is to write into _admin.pbmOp_ first for the replicaset they're in.
   1. `pbm-agent` processes that didn't acquire the lock log _"Backup has been scheduled on another replset node"_ and ??? goes back to listening/watching _admin.pbmCmd_ for the next command.???
1. The `pbm-agent` that took the log runs through the pbm/backup.go Run() command.
   1. Upserts the backup metadata document in _admin.pbmBackup_.
   1. Runs the dump, updates _admin.pbmBackup_ that the dump is complete for that replicaset
   1. If non-sharded replicaset no wait. If a shard replicaset it waits to see that the whole cluster dump is done. If a configsvr replicaset it watches the _admin.pbmBackup_ document periodically (once per second) until it sees that all shards have `StatusDumpDone` (or the later step `StatusDone`). When all replicasets have finished the dump the parent level "status" field is set to "done"
   1. After the dump(s) are all done Oplog slices are made by function ???