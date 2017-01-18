## Physical Topology
Our physical topology is configured as follows

![](https://raw.githubusercontent.com/wiki/lappis-tools/chef-lappis/images/physical_topology.png)

## Logical Network Topology

### Hosts and VM's

There are three main hosts in infrastructure, Solarian, Imperius and Polaris. Each node contains some virtual machines that pertences to the same network(10.0.0.0/24). The hosts and virtual machines have static IP's between 10.0.0.2 and 10.0.0.170. The remaining IP's are destinated to DHCP at LAPPIS workspace(room 36).  

Some services must be externally accessible by the network 164.41.86.0/24. For this we have six public IP's, from 164.41.86.12 to 164.41.86.17. All of them are attached to the Firewall virtual machine, where some security policies are defined and the correctly proxypass is configured to each LAPPIS's external service.  

The IP 164.41.86.13 is used to grantee the access to the external route in a Solarian's interface. OpenNebula uses this to setup anothers external IP's to the internal virtual machines. So we have five free remaining IP's to use for external services.    

### Switches and Modems

The room 36 network is connected to the internet by the switch TP-LINK(S-LAPPIS). This switch provides the external IP to Solarian and the modem TP-LINK(M-LAPPIS). The modem provides a wi-fi connection to the network 10.0.0.0/24 and is wired connected to the switch(S-DELL), which provides the internal network access to hosts and virtual machines.

### LAPPIS's Container  

A FreeBSD machine is configured like a modem and a optical cable provides the internet access to the UnB external network 164.41.86.0/24. Two routers provides the wireless access. First (lappisair) provides unrestricted access to the coders and the other (open-lappis) provides limited access to visitants.

## Network machine

Our logical network counts with the following machines:  
 - Squid: Proxy cache machine.  
   Stores some EPEL packages required by CentOS and other RedHat based OS's.  
   [Squid documentation](http://www.squid-cache.org/)

 - Services: LAPPIS's common workspace.  
   Acts like Chake workspace and users central.

 - Firewall: firewall and redirect rules.  
   Defines security policies for external access and provides accessibility to some internal VM's across external network.

 - Backup-lappis: FGA's Portal backups machine.  
   Stores daily backups of FGA's Portal.

 - Reverse Proxy: Letsencrypt and Nginx machine.  
   Redirects access to lappis.rocks subdomains and provides security Letsencrypt certificate for the services.

 - Homologa-Portal-fga: FGA's homologation Portal.  
   Used to test new features before deploying.

 - Boca: Boca service machine.  
   Provides Boca service used for competitive programming.  
   [Boca documentation](https://www.ime.usp.br/~cassio/boca/)  
   [LAPPIS boca](https://boca.lappis.rocks)  

 - Rocket chat: Rocket chat service machine.  
   Provides Rochet chat service used for communication between LAPPIS coders.  
   [Rocket chat site](https://rocket.chat/)  
   [LAPPIS Rocket chat](https://chat.lappis.rocks)  
  
 - CodeSchool: Code School service machine.  
   A code academy to learning programming.  
   [CodeSchool repository](https://github.com/fabiommendes/codeschool)  
   [LAPPIS CodeSchool](https://codeschool.lappis.rocks)  

 - Moodle-CB: Moodle-CB service machine.  
   Open source platform to help basic computation classes at Unb-gama.  
   [Moodle documentation](https://moodle.org/?lang=pt_br)  
   [LAPPIS Moodle-CB](https://moodle.lappis.rocks)

## Automatization 

### Script to boot VM's

There are a problem with OpenNebula 12.01: The virtual machines when hosts start, stay in UNKNOWN or POWEROFF mode. To resolve this problem we created a script to test the connection with servers and restart the virtual machines on each OpenNebula node.  
It contains six steps: 
 - Wait for OpenNebula's hosts starting;
 - Restart all virtual machines;
 - Wait for Service's initialization;
 - Execute Service's command by ssh to define external routes inside virtual machines;
 - Wait for Firewall's initialization;
 - Execute Firewall's script to setup IPTABLES rules;

It is located at `/var/lib/one/remotes` at OpenNebula's SunsStone machine.

### Script to setup External Routes

We need to define a route to turn some virtual machines externally accessible on each of them. For this we created a script that is installed on services and can be executed by the following commands:  
```bash
uproute test #to test 
uproute route #to set routes
```
This script is executed automatically after each OpenNebula's Sunstone restarting by the initialization script.  

To configure the virtual machines that will be externally accessible you must add it's name and IP at the configuration file before setup routes. This file is located at `/etc/lappis.conf/routes.conf` at Service machine.  

To install or update the script run:
```bash
sudo ./install.sh
```
This script is located at `chef-lappis/scripts/services/routes-controller`

### Firewall's script
This script execute some IPTABLES commands to setup a LAPPIS security policies to the external access of our services. This script is automatically executed after each OpenNebula's Sunstone restarting by the initialization script.  
This script is located at `/etc/iptables.up.rules` at Firewall machine.