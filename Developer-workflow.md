##Developer workflow

###Development environment setup

This section helps in setting up the development environment for anyone who wishes to contribute to the project.

**1**. ####Clone the gdeploy repo

   ` git clone git@github.com:nandajavarma/gdeploy.git`

   ` cd gdeploy`

2. ####Install the library module glusterlib:

   ` python setup.py install`

    OR

    ` echo "export PYTHONPATH=$PYTHONPATH:'/path/to/gdeploy/glusterlib/'" >> ~/.bashrc`

3. ####Install dependent libraries:

   >setuptools does not install the required libraries as of now (we have out reasons ;-) )

   If you are using pip, you can do: 

   `pip install -r requirements.txt`

    else install Ansible using your favorite tool. :-)

4. ####Export the Ansible custom modules in the repo so that ansible can read it:

   Set the environment variable ANSIBLE_LIBRARY to point to gdeploy/modules

   `echo "export ANSIBLE_LIBRARY=$ANSIBLE_LIBRARY:'/path/to/gdeploy/modules/'" >> ~/.bashrc`
 
   OR

   Copy gdeploy/modules to inside Ansible-modules-extras directory

   `cp /path/to/gdeploy/modules/* /usr/lib/python-*/ansible/modules/extras/system/.`

5. ####Make the playbooks(we call it templates) inside the repo accessible for Ansible.

   Set the environment variable GDEPLOY_TEMPLATES to point to gdeploy/ root directory

   `echo "export GDEPLOY_TEMPLATES'/path/to/gdeploy/'" >> ~/.bashrc`

    That's it! Try running gdeploy.


>If you have made any changes, to apply the changes to the binary gdeploy run the command:

> `python setup.py develop`
