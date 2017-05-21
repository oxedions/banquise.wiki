# What is Banquise ?

Banquise is composed of two things:
- a layer over Salt Stack, designed to use full power of Salt while having a cluster oriented flexible structure
- a group of states already prepared to deploy quickly a standard cluster of nodes (HPC cluster, small company office/work-stations, etc)

For example, with Banquise, you can easily configure, deploy, update and maintain an HPC cluster with:
- a base core (repository, dhcp, dns, ntp, pxe)
- a job scheduler (slurm)
- a monitoring (shinken/webui2)
- a network file system (nfs)
- an authentication (ldap/phpldapadmin/sssd)

Or you can do the same for a small company IT network with:
- a base core (repository, dhcp, dns, ntp, pxe)
- a network file system (nfs)
- an authentication (ldap/phpldapadmin/sssd)
- a desktop state (Gnome, LibreOffice, Firefox, ...)

Or you can mix, create, etc, Banquise is flexible.

Starting from Alpha 3, with Banquise you can:

- create your own types and groups of nodes, and set their desired states
- create your own networks, and set their use for each node
- create totally independent states, and provide monitoring to be used
- integrate Banquise inside another network with the possibility to use client side only