# What is Banquise ?

Banquise is composed of two things:
- a layer over Salt Stack, designed to use full power of Salt while having a cluster oriented flexible structure
- a group of states already prepared to deploy quickly a standard cluster of nodes (HPC cluster, small company office/work-stations, etc)

![Servers-0051 13.jpg Author: Helpameout. https://commons.wikimedia.org/wiki/File:Wikimedia_Servers-0051_13.jpg](https://upload.wikimedia.org/wikipedia/commons/thumb/7/72/Wikimedia_Servers-0051_13.jpg/640px-Wikimedia_Servers-0051_13.jpg)

For example, with Banquise, you can easily configure, deploy, update and maintain an HPC cluster with:
- a base core (repository, dhcp, dns, ntp, pxe)
- a job scheduler (slurm)
- a monitoring (shinken/webui2)
- a network file system (nfs)
- an authentication (ldap/phpldapadmin/sssd)

![Dual Dell monitor workstation setup.jpg. Author: Ricardo Moctezuma López. https://commons.wikimedia.org/wiki/File:Dual_Dell_monitor_workstation_setup.jpg](https://upload.wikimedia.org/wikipedia/commons/7/7a/Dual_Dell_monitor_workstation_setup.jpg)

Or you can do the same for a small company IT network with:
- a base core (repository, dhcp, dns, ntp, pxe)
- a network file system (nfs)
- an authentication (ldap/phpldapadmin/sssd)
- a desktop state (Gnome, LibreOffice, Firefox, ...)
\\
\\
Or you can mix, create, etc, Banquise is flexible.
\\
\\
Starting from Alpha 3, with Banquise you can:

- create your own types and groups of nodes, and set their desired states
- create your own networks, and set their use for each node
- create totally independent states, and provide monitoring to be used
- integrate Banquise inside another network with the possibility to use client side only