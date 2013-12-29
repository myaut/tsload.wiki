### vPerfGenerator v 0.1

Proof-of-concept release that implements very basic functionality of vPerfGenerator 

Features:
* JSON-TS protocol client for agent and server (readiness about 95 %)
* Basic functionality for agents: logging, threads, hashmap's and queues (readiness about 80 %)
* TS loader daemon (readiness about 70 %, run-tsload moved to next release)
* Workload processing: modules, parameters, processing multiple workloads  (readiness about 60 %)
* Scala-based web-interface/server (dead)

### TSLoad v 0.2

Iterative release, that implements most functionality of TSLoad except for monitorting and modules

Agent features:
* [DONE] Cross-platform agent: porting agent to Windows and Solaris
* [DONE] Refactoring: split JSON-specific, agent-specific and generic code
* [PARTIAL] Threadpools API
  * Binding to CPUs API
* [BUGS] Large memory pool instead of libc's heap to eliminate ENOMEM for memory-intensive workloads
  * Feature is still EXPERIMENTAL
* [DONE] standalone tool run-tsload + "fake agent"
* [BUGS] Time source with nanosecond resolution
  * time unit tests fails on all platform, because tm_sleep_nano is broken.
* [DONE] Autoconf-like configurable build
* [PARTIAL] HostInfo (uname, cpu-memory topology, network interfaces and filesystems)
  * Network and filesystems still have to be implemented
  * DiskInfo need to support volume managers, etc.
* [DONE] Workload parameter meta-types
* [BUGS] Unit testing
  * Some tests still fails on Windows
* [PARTIAL] Libraries API documentation
  * Integrated with Doxygen, but needs better comments in code and separate docs in doc/
* [PARTIAL] Integration with OS tracing facilities: ETW, DTrace and SystemTap
  * Has to implement type translators, also ETW version is a bit buggy
* [PARTIAL] Random generators/variators API
  * OS/lib-independent generators and os-dependent generators (i. e. /dev/*random)
* [DONE] Request dispatchers
* [NOTIMPL] Workload request chaining
* [NOTIMPL] Per-step parameters 
* [NOTIMPL] Service integration
  * daemonize() on UNIX platforms that does fork() and implementation as Windows Service
  * SMF, systemd, sysVinit files
* [NOTIMPL] Packaging system integration
  * IPS (Solaris), RPM (Linux), MSI (Windows)

Server features:
* [DONE] Server message routing via Twisted
* [PARTIAL] User authorization and management
  * Needs user management interface for administrator
  * Roles
* [DONE] Web/CLI interface basics
* [PARTIAL] Experiment service 
* [NOTIMPL] TimeSeries DB - file-based store that is optimized for sequental nature of time series: uses pickle() of tuples
* [NOTIMPL] Experiment resource manager and scheduler. Allows to allocate agent resource, and they are busy, put experiment on queue
* [PARTIAL] Experiment creation interface in CLI/GUI
  * Can create experiment in CLI, but only view it in GUI

### TSLoad v 0.3 - 1.0

Features:
* TS monitor implementation and server support for monitoring
* Loader/monitor modules for cpu, mem, i/o
* More platforms to support (First of all - BSD)