## Project

Puppet

## Category

ports

## Developers

* Puppet Team puppet@

## Links

* Puppetlab's FreeBSD slack channel https://puppetcommunity.slack.com/messages/C6CK0UGB1/

## Status

This summer has seen the creation of a puppet@ team to help maintaining the ~30 Puppet-related ports in the FreeBSD ports tree.  These ports used to be maintained by various committers that from time to time introduced some delays when updating a port waiting for a maintainer approval on another port.

Puppet 5 hit the FreeBSD ports tree (sysutils/puppet5). The C++ version of Facter (sysutils/facter) got a lot of love and is now a drop-in replacement of the previous Ruby version of Facter (sysutils/rubygem-facter); it is the default facts source for the Puppet 5 port.

Work continues bringing-in Puppetserver 5 to the FreeBSD ports tree, and keeping all the ports up-to-date.

## Open Tasks

* The pkgng package provider has some minor issues (it breaks things when no repos are configured, and is not working properly from the context of the MCollective package agent)
* The databases/puppetdb[345] and sysutils/puppetserver[45] ports rely on Closure/Java and download compiled jar files instead of building them from source.