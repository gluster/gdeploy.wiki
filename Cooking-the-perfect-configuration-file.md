## gdeploy <3 configuration files

gdeploy uses the cool and awesome capabilities of Ansible to deploy on multiple servers whatever it is asked to. Initially, gdeploy used to be gluster deploy, which was basically a set of playbook files that lets you setup backend and create volumes. But the problem with playbooks is that, they are yamls, static, less user friendly(if the user is not familiar with ymls), and more over felt very hard coded to us. So we decided to build gdeploy, which takes in data from the user via a configuration file and fed it to Ansible playbooks and templates we have written (for out very own Ansible modules). So gdeploy's major job is to  parse, validate, and formatting the user given data and call appropriate Ansible playbooks. Sounds pretty straight forward, right? Okay, enough with the hizzztory. Now fun stuff:

## hosts section

'hosts' section can be considered as the Queen of our configuration file. We expect the user to list all the remote machines, on which each operation is to be executed, under this section. gdeploy will take the liberty to go ahead and do whatever it is said to in all these machines. But this behavior can be overridden in most of our features. We will get to that soon.

That takes us to the way gdeploy discriminates operations it can do(or to put it out boringly, the sections in configuration files). gdeploy, being the descendant of gluster deploy, considers deployment of GlusterFS its main motive of life. Hence, all the core GlusterFS deployment operations are termed as gdeploy core sections and everything else is gdeploy feature sections(as in additional features). 

## Core sections:
1. **backend-setup** - Sets up back-end for volume creation as per the performance requirements. 
2. **backend-reset** - Resets the back-end setup (duh!)
3. **peer** - Probes and detaches hosts to form and destroy Trusted Storage Pools respectively.
4. **volume** - Creates and configures Gluster volumes
5. **clients** - Mounts and un-mounts the Gluster volume. Supported filesystems types are: fuse, nfs, and cifs.

## Feature sections:

Each of these feature sections, unlike the core sections, are independent. Once we parse a section, validates, and run whichever playbook it is supposed to, that section is dead to gdeploy. Don't expect it to remember the ex-section. gdeploy moves on pretty fast.

1. **snapshot** - Manages GlusterFS snapshots
2. **quota** - Sets and removes quota limits on GlusterFS volumes
3. **geo-replication** - Manages geo-replication of Gluster volumes
4. **nfs-ganesha** - Automates deployment of NFS-Ganesha feature of GlusterFS
5. **ctdb** - Configures CTDB clusters
6. **RH-subscription** - Red Hat 'subscription-manager' set-up.
7. **firewalld** - Adds and removes firewalld ports and services.
8. **service** - Starts, stops, restarts, reloads, enables, and disables systemd services.
9. **shell** - Execute shell commands in remote machines.
10. **update-file** - Copy file from local to remote or edits or updates remote file
11. **yum** - Install or remove packages using yum package manager.

Pretty neat, huh? It is about to get neater!
There are some additional things that will help you write your configuration file.

### Using Unix style patterns.

### Overriding the 'hosts' section and running feature operations on one or more specific hosts(s)

### Using the same section name more that once in a configuration file. 
> Or Python dictionaries and how we worked our way around duplication being an absolute no no.



That's all, folks! You have all the ingredients you need for your first yummy and healthy batch of configuration files. Bon Appétit!