# Welcome to the pdwfs wiki!

## Ideas
* SLURM plugin to setup and teardown the Redis servers infrastructure,
* writers for asynchronous I/O (software burst buffer), processes running next to Redis instances that write new Redis file data on filesystem
* I/O operation stats gathering (like Selfie) in Redis instances, dump stats in file or database on teardown
* try aternative Redis-protocol-speaking database (e.g. ARDB + RocksDB, the latter being adapted for fast storage system like SSD, Optane?)
* re-coded alternative to Redis adapted to pdwfs (e.g. https://github.com/JCapul/kvdroid), feature: binary protocol, ??
* redis-protocol proxy server for a hierarchical/tiered data transfer infrastructure (to cope with hero runs with +100,000 clients)
* secured data transfer infrastructure with spiped
* read-cache mode: Redis instances used as read cache for files on FS, 2 options: files are read by the application and sent in Redis for caching or a dedicated reader process receives read notifications from a channel and push file data in Redis instances
