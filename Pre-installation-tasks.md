**IMPORTANT: The system to be built MUST be behind the NAT-ed firewall during entire installation, in order to exclude possibilities of hack-ins through the default accounts.**

Download the latest NGNMS code by cloning the git repository if you want to install everything from source code.

For your convenience, we also have ISO Live CD of the workstation and VMWare OVA images of the server installations of NGNMS - at the time of writing of this document this is NGNMS 3.5 and files are published on SourceForge:
https://sourceforge.net/projects/ngnms/

Configure your hardware per requirements above and complete the installation of OS.
In case if using our virtual appliance, login as **ngnms** user (password: **optoss**) and customize your session, screen size, etc.

**SET THE TIME ZONE TO UTC or LONDON.** We expect the clock to be on GMT, in order to correctly display multi time-zone events. The system will work in your local timezone still, but you will quickly become confused if some of your network and server equipment is not set to the same local timezone. On contrary, if all equipment is in the same timezone as your NGNMS, things will work just fine.

From here, this manual assumes that you are logged in as **root** user on the future NGNMS system. On newer systems you have probably created an account for system management, which could be **ngnms** itself.  In this case do:
`sudo su -`
to become root now.
 
**CONFIGURE AND ACTIVATE LOCAL IPTABLES or FIREWALLD NOW!**
