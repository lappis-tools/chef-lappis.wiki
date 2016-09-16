## New provided services

LAPPIS infrastructure provides a serie of services that can be used from inside or outside the lab. Actually, we count with several applications available under our new main domain [lappis.rocks](https://lappis.rocks), they are:

  - **Boca** - An online judge for submitting competition programming exercises. It's available at: [boca.lappis.rocks](https://boca.lappis.rocks).

  - **Portal** - A homologation instance of [Noosfero](http://noosfero.org) to provide [fga.unb.br](http://fga.unb.br) social environment. It's available at: [portal.lappis.rocks](https://portal.lappis.rocks).

  - **Rocket Chat** - An instance of [Rocket.Chat](https://rocket.chat) to provide communication channels for LAPPIS teams. It's available at: [chat.lappis.rocks](https://chat.lappis.rocks).

  - **Hubot** - An instance of [Hubot Rocketchat](https://github.com/RocketChat/hubot-rocketchat) to provide network/infra consults via chat message channels. Still under development.
 
  - **OpenNebula** - A virtualization environment configured using [OpenNebula](http://opennebula.org/) cloud system. Not available from outside of LAPPIS network.

## Older services

LAPPIS were providing services under [lappis.unb.br](http://lappis.unb.br)/\<service\>. All older services are being migrated to the new domain, but there are some of them that won't be continued. They are:

  - **Redmine** - A [Redmine](http://www.redmine.org/) instance to provide wiki functionality to LAPPIS projects. Won't be needed anymore, each project will use the repository wiki from now on.

  - **Dotproject** - A [DotProject](http://www.dotproject.net/) instance to be used by some courses at University of Brasília. Not needed anymore.

  - **Moodle** - A [Moodle](https://moodle.org/) instance to provide auto-correction tools for beginner courses. Will be migrated soon. It's available at: [lappis.unb.br/moodle](http://lappis.unb.br/moodle)

***

## Firewall rules

Our firewall machine is responsible for filtering requests and redirect them to the correct machine. Our new services are provided via [Nginx](http://nginx.org) and the older ones via [Apache](https://httpd.apache.org/). 

The firewall machine redirects to our Nginx instance or to the old Apache machine while it is still alive. Soon the Apache vm will no longer be used and probably the nginx and firewall machines will be merged, the same machine will do both works.

**OBS**: Nginx provides better efficiency than Apache servers and conf files are cleaner, because of it's cleaner syntax. Read [this article](http://arstechnica.com/business/2011/11/a-faster-web-server-ripping-out-apache-for-nginx/) to understand why we migrated to Nginx.