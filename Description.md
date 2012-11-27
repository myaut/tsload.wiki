_vPerfGenerator_ is a set of tools that allows complex benchmarking of virtualized and physical computational systems. Modern performance testing tools can be classified as follows:
* Real-world testing: testing using real applications and real workload (i.e. on production systems). This is best option for performance testing, but it is too idealistic. Also we need performance evaluation **before** we comission production system.
* Simulated workload - synthetic workload which is simulates real workload as closely as possible (i.e. HP LoadRunner, Sun FileBench)
* Microbenchmarks - synthetic test which is intended to test single subsystem (like disk,  cpu) in very simple manner. Classical example of microbenchmark utility is Unix dd which sequentally writes data to disk/on filesystem. 

vPerfGenerator mixes all of this approaches:
1. Information on performance is taken from production systems and represented as set of time series of requests
2. Based on these time sets, vPerfGenerator creates workload on real applications (like PostgreSQL or some system) or on micro-benchmarks.
3. vPerfGenerator creates set of monitoring reports that can be used for further performance analysis

## Architecture

Dataflow for vPerfGenerator is shown on this picture:    
![Architecture](http://funkyimg.com/u2/2711/579/415543vperfgenerator-arch.png)

vPerfGenerator architecture has three major parts:
*  Server that manages experiments and provides various user interfaces (Web-UI, CLI)
*  Loader agent that runs on testing system or on client system (for expirements involving network client system should be split from testing system)
*  Monitor agent that runs on testing system and collects monitoring reports

Agents are written on C, while Server is written on Scala. Agents are communicating with Server using [[JSON-TS]] protocol. 