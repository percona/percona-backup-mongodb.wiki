All pitr related chunks are stored in `pbmPitr` prefix/subfolder inside the pbm storage.
Each replset stores its chunks inside a separate subfolder. Inside chunks split by month and day prefix.
The chunk names flows pattern `<start_timestamp_unix>`.`<end_timestamp_unix>`.`oplog`.`<archive_fomat_suffix>`, for example `1590883231.1590883831.oplog.snappy`. Where start_timestamp_unix and end_timestamp_unix is the cluster time' timestamp of respectively first and the last event captured by the the chunk.
So when sorted by name the layout makes a consequent timeline. Where the first TS of the current chunk is the last TS of the previous one.

### Example
For example, for the given config
```yaml
...
storage:
  type: s3
  s3:
    endpointUrl: http://127.0.0.1:9000
    bucket: bkt
    prefix: pbm
    credentials:
      ...
```
the layout gonna be
```
...
pbm <-- prefix
 |
  --- pbmPitr        <-- PITR subprefix (subfolder)
       |
        ---configRs         <-- repset name
       |
        --- rs0             <-- repset name
       |
        --- rs1             <-- repset name
             |
              --- 613
                   |
                    --- 18413
                          |
                           --- 1590883231.1590883831.oplog.snappy        <-- oplog chunk
                          |
                           --- 1590883831.1590884431.oplog.snappy
                          |
                           --- 1590884431.1590885032.oplog.snappy
                   |
                    --- 18414
                        . . .
             |
              --- 614
                . . . 
```