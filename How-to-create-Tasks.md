
All tasks must follow these rules. 
----------------------------------

### Idempotence
Tasks must be [idempotent](https://en.wikipedia.org/wiki/Idempotence). A task may fail at any point. A task may get re-run many times, with the same effects. 

### Immutability
Tasks consume and produce "targets" (inputs and output). Targets are S3 files and folders. S3 targets must be **written once and then never modified**; i.e. targets are immutable. 

### One writer, many readers.
A golden Rule is that each S3 directory may only be written to by one type of task. There is only task that may write to an S3 directory. You can read a directory from multiple tasks.

