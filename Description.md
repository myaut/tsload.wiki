_vPerfGenerator_ is a set of tools that allows complex benchmarking of virtualized and physical computational systems. Modern performance testing tools can be classified as follows:
* Real-world testing: testing using real applications and real workload (i.e. on production systems). This is best option for performance testing, but it is too idealistic. Also we need performance evaluation **before** we comission production system.
* Simulated workload - synthetic workload which is simulates real workload as closely as possible (i.e. HP LoadRunner, Sun FileBench)
* Microbenchmarks - synthetic test which is intended to test single subsystem (like disk,  cpu) in very simple manner. Classical example of microbenchmark utility is Unix dd which sequentally writes data to disk/on filesystem. 

vPerfGenerator mixes all of this approaches:  
1. Information on performance is taken from production systems and represented as set of time series of requests  
2.  Based on these time sets, vPerfGenerator creates workload on real applications (like PostgreSQL or some system) or on micro-benchmarks.  
3. vPerfGenerator creates set of monitoring reports that can be used for further performance analysis  

## Architecture

Dataflow for vPerfGenerator is shown on this picture:    
![Architecture](http://funkyimg.com/u2/2711/579/415543vperfgenerator-arch.png)

vPerfGenerator architecture has three major parts:
*  Server that manages experiments and provides various user interfaces (Web-UI, CLI)
*  Loader agent that runs on testing system or on client system (for expirements involving network client system should be split from testing system)
*  Monitor agent that runs on testing system and collects monitoring reports

Agents are written on C, while Server is written on Scala. Agents are communicating with Server using [[JSON-TS]] protocol. To support multiple types of workload and monitoring abilities, vPerfGenerator is modular. When agent starts, it loads all available modules from MODPATH which are actually shared libraries and registers them.

### Loader agent

Key part of vPerfGenerator is tsload loader that generates workload on testing system. It may be run as daemon, then it connects to vPerfGenerator server instance and receives tasks from or as standalone application, then all configuration is read from files (in JSON format). 

After _workload_ configuration is received (from server of files), it prepares environment (i.e. allocating system resources), than notifies server that it is ready to start workloads. After confirmation is received, agent runs requests until time serie associated with workload is not ends or explicit ending of experiment is requested. 

Workload is run in thread pool, that means that requests are executing concurrently according to _multithread coefficent_ (it provided with the rest of workload configuration). All time is split into small amounts of time called _quantums_, and _time serie_ of workload is a vector, which identifies how many requests we should run during quantum. 

Considering all of above, workload is identified by:
* Parameters of workload
  * Request parameters describe all requests that will be executed. They are not varying during experiment, but you can run two workload simultaneously with different request parameters
  * Technical parameters describe what system resources are involved in experiment: i.e. names of network interfaces
* Parameters for thread pool including multithread coefficent and quantum length
* Time serie of workload

Sets of parameters and it's possible values are provided by modules. For example here is possible parameters for dummy module (used for testing):
<table>
<tr><th>type</th><th>name</th><th>data type</th><th>range</th><th>description</th></tr>
<tr><td>Request</td><td>filesize</td><td>size</td><td>1 byte - 1 Tb</td><td>Size of file which would be benchmarked</td>
<tr><td>Request</td><td>blocksize</td><td>size</td><td>1 byte - 16 Mb</td><td>Size of block which would be used</td></tr>
<tr><td>Technical</td><td>path</td><td>string</td><td>len &lt; 512</td><td>Path to file</td></tr>
<tr><td>Request</td><td>test</td><td>stringset</td><td>read, write</td><td>Benchmark name</td></tr>
</table>

See also [[Workload parameters]]

### Monitor agent

Monitor is completely independent from loader, but obviously it should run on testing system. It collects various statistics from system, and sends it to server in on-demand manner. It is modular like tsload (moreover, it will use same routines for loading modules). 

Each module provides _monitoring schema_ about what information and how can be collected. Then user chooses required monitors during experiment, and they run until experiment finishes. Server stores monitor data into database, and may export this information to various tools like Rweb. 