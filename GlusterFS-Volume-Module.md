### glusterfs_volume - Create, delete, start, stop GlusterFS Volumes  

* [Synopsis](#Synopsis)
* [Requirements](#Requirements)
* [Options](#Options)
* [Examples](#Examples)

### Synopsis  
* Create, delete, start, and stop volumes
* Volume options can be set and unset with this module
* Supports multiple volume types: distribute, distribute-replicate, arbiter, etc.

### Requirements  
* GlusterFS packages
* Python 2.7 and above

### Options  

| parameters | required | default | choices | comments |
| --- | --- | --- | --- | --- | 
| arbiter_count | no | no |  | Number of arbiter bricks to use |
| bricks | yes | |   | Bricks that form the GlusterFS volume. The format of the bricks would be hostname:mountpoint/brick_dir alternatively user can provide just mountpoint/birck_dir, in such a case nodes variable has to be set |
| disperse_count | | |  | Disperse count for the volume. If this value is specified, a dispersed volume will be  created |
| force | no | | **yes** / ** no ** | Force option will be used while creating a volume, any warnings will be suppressed. |
| nodes | no | |  | If the bricks are provided in host:brick format this field is not necessary. If the bricks are provided in mountpoint/brick_dir format nodes field is mandatory and one to one mapping is done between nodes and brick_dirs. |
| redundancy_count | no | |  | Specifies the number of redundant bricks while creating a disperse volume. If redundancy count is missing an optimal value is computed. |
| replica_count |  | | `2' / `3' | Replica count while creating a volume. Currently replica 2 and replica 3 are supported. |
| state | yes | | **present** / **absent** / **started** / **stopped** / ** set ** | If value is present volume will be created. If value is absent, volume will be deleted. If value is started, volume will be started. If value is stopped, volume will be stopped. |
| transport | no | tcp | **tcp** / **rdma** / **tcp,rdma** | The transport type for the volume. |
| name | yes | |  | Name of the volume. Refer GlusterFS documentation for valid characters in a volume name. |



### Examples    