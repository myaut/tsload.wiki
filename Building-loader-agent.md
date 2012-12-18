### SCons

We use SCons (http://www.scons.org/download.php) as a build system.

HowTo for SCons setup: http://www.scons.org/doc/HTML/scons-user/x167.html

Dependencies: Generally, you need to have a gcc4 compiler to be installed in the system.



### Building agent

**`сd <PROJECT_HOME>/generator-agent`**

**`scons -Q`**

All agent files would be under _<PROJECT_HOME>/generator-agent/build_ directory.

_<PROJECT_HOME>/generator-agent/build/etc/tsload.cfg_ - config example

_<PROJECT_HOME>/generator-agent/build/bin/tsload_ - agent binary file

_<PROJECT_HOME>/generator-agent/build/mod_ - a set of micro-benchmarks