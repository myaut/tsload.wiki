### SCons

We use SCons (http://www.scons.org/download.php) as a build system.

HowTo for SCons setup: http://www.scons.org/doc/HTML/scons-user/x167.html

Dependencies: Generally, you need to have a gcc4 compiler to be installed in the system.



### Building agent

**`сd <PROJECT_HOME>/generator-agent`**

**`scons -Q`**

All agent files would be under <PROJECT_HOME>/generator-agent/build directory.

<PROJECT_HOME>/generator-agent/build/etc/tsload.cfg - config example

<PROJECT_HOME>/generator-agent/build/bin/tsload - agent binary file

<PROJECT_HOME>/generator-agent/build/mod - a set of micro-benchmarks