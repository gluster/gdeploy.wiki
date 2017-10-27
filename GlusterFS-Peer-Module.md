### glusterfs_peer  -  Manage GlusterFS peers     

* [Synopsis](#Synopsis)
* [Requirements](#Requirements)
* [Options](#Options)
* [Examples](#Examples)

### Synopsis  
* Attach or detach GlusterFS peers

### Requirements  
* GlusterFS packages
* Python 2.7 and above

### Options  

| parameters | required | default | choices | comments |
| --- | --- | --- | --- | --- | 
| force | no | no |  [**yes** / **no**]  | Valid only for detaching a peer, by default force=no |
| nodes | yes | |   | Nodes that have to be probed to form a cluster. Do not include the node from which peers are probed |
| state | yes | |  [**present**/**absent**]  | Whether the given hosts are to be probed or detached. This is a list variable. |

### Examples    

* Probe the peers from 10.70.42.25

```
 ---
 - hosts: 10.70.42.25
   remote_user: root
   gather_facts: no

   tasks:
   - name: Creates a Trusted Storage Pool
      peer:
          state: present
          nodes:
                - 10.70.43.1
                - 10.70.43.2
                - 10.70.43.3
```

* Detach the peers from 10.70.42.25

```
---
- hosts: 10.70.42.25
  remote_user: root
  gather_facts: no

  tasks:
  - name: Creates a Trusted Storage Pool
    peer:
       state: absent
       nodes:
          - 10.70.43.1
          - 10.70.43.2
          - 10.70.43.3
```

* Detach the peers from 10.70.42.25 by force

```
---
- hosts: 10.70.42.25
  remote_user: root
  gather_facts: no

  tasks:
  - name: Creates a Trusted Storage Pool
    peer:
       state: absent
       nodes:
          - 10.70.43.1
          - 10.70.43.2
          - 10.70.43.3
       force: yes
```