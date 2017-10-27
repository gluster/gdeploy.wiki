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
| bricks | no | |   |  |
| disperse | no | |  |  |
| disperse_count | no | |  |  |
| force | no | |  |  |
| nodes | no | |  |  |
| redundancy_count | no | |  |  |
| replica_count |  | |  |  |
| state |  | |  |  |
| transport |  | |  |  |
| name |  | |  |  |



### Examples    