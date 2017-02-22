## gdeploy <3 configuration files

So you want to cook your first configuration file, huh? Awesome! It is pretty straight forward. gdeploy need a couple of sections for each of the operation it supports. So here it goes...

## hosts section

'hosts' section can be considered as the Queen of our configuration file. We expect the user to list all the remote machines, on which each operation is to be executed, under this section. gdeploy will take the liberty to go ahead and do whatever it is said to in all these machines. But this behavior can be overridden in most of our features. We will get to that soon.

That takes us to the way gdeploy discriminates operations it can do(or to put it out boringly, the sections in configuration files). gdeploy, being the descendant of gluster deploy, considers deployment of GlusterFS its main motive of life. Hence, all the core GlusterFS deployment operations are termed as gdeploy core sections and everything else is gdeploy feature sections(as in additional features). 

## Core sections:
1. **backend-setup** - Sets up back-end for volume creation as per the performance requirements. 
2. **backend-reset** - Resets the back-end setup (duh!)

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
12. **script** - Executes a custom shell script present in the local in remote machines.
13. **openshift-ctl** - gdeploy section to handle openshift pod setup and configuration.
14. **peer** - Probes and detaches hosts to form and destroy Trusted Storage Pools respectively.
15. **volume** - Creates and configures Gluster volumes
16. **clients** - Mounts and un-mounts the Gluster volume. Supported filesystems types are: fuse, nfs, and cifs.


Pretty neat, huh? It is about to get neater!
There are some additional things that will help you write your configuration file.

### Using Unix style patterns.

### Overriding the 'hosts' section and running feature operations on one or more specific hosts(s)

### Using the same section name more that once in a configuration file. 
> Or Python dictionaries and how we worked our way around duplication being an absolute no no.



That's all, folks! You have all the ingredients you need for your first yummy and healthy batch of configuration files. Bon Appétit!