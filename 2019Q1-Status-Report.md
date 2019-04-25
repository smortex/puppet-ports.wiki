## Project

Puppet

## Category

ports

## Developers

* Puppet Team puppet@

## Links

* PuppetLab's FreeBSD slack channel https://puppetcommunity.slack.com/messages/C6CK0UGB1/

## Status

Since our last status report last year, the puppet@ team regularly updated the Puppet ports to catch on upstream releases.  We also added new ports, including devel/rubygem-pdk (a Ruby command-line tool to facilitate easy, unified development workflows for Puppet modules) and sysutils/rubygem-bolt (a Ruby command-line tool for executing commands, scripts, and tasks on remote systems using SSH and WinRM).

The [switch to 64 bits inodes](https://svnweb.freebsd.org/base?view=revision&revision=318736) in FreeBSD 12 [broke the Puppet Server](https://github.com/jnr/jnr-posix/issues/126).  Work is ongoing to fix the broken dependencies.  A workaround has been committed in the jnr-posix project, and a more future-proof fix is currently work-in progress across [jffi](https://github.com/jnr/jffi/pull/66), [jnr-ffi](https://github.com/jnr/jnr-ffi/pull/189) and [jnr-posix](https://github.com/jnr/jnr-posix/pull/133).  In the meantime, users of FreeBSD 12 and 13 can install the Puppet Server in a FreeBSD 11 jail.

FIXME: Add a note about DEFAULT_VERSIONS=puppet=6 and USES=puppet:6+

## Open Tasks

* We are looking for Java developers who can review the patches to fix 64 bits inodes support in the Java stack.  If you are used to Java, please report feedback directly on the GitHub issues. linked above