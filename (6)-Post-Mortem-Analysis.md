#Post-Mortem Analysis
###What worked well:
* Communicating with each other

    * Meeting in person

    * Using slack

* Using doodle polls

    * Coordinating personal schedules to plan and attend team meetings

* Relying on midterm materials

    * Building on an existing codebase saved some time 

* Chameleon scale-out, for the most part

    * Batch creation of virtual machines was extremely helpful

* Github was a great tool for collaboration and code/documentation versioning

* Communicating with clients about their priorities and aims

* Ansible - MVP
    * Simplified the time to spin up makeflow node docker containers on each instance (No longer need to SSH into an instance and send docker makerflow) Single command from master would start up docker and makeflow for each node instance.


###What didn't work well:

* Getting distracted by cool but unnecessary visualization tools

* Ansible Tower - Nice interface, but free trial limited to 10 hosts, not enough room to scale

* Too many workers per instance

    * Or too few workers per instance. Workers per instance didn’t matter, meaning 40 core VM’s were as valuable as 2 core VM’s. 

* Matlab runtime

    * Needed a specific version, as Matlab Runtime not backwards compatible

    * Somehow seems to be escaping containers or being processed managed outside of our control

* HPC system
    * Containers were not available


###What you would do differently:

* Start testing visualization earlier

* Identify early and stay focused on minimum viable product

* Consult with Client and instructors earlier when facing difficulties

* Assess available resource for data processing, nodes for MoLS processing 
