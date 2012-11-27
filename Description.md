_vPerfGenerator_ is a set of tools that allows complex benchmarking of virtualized and physical systems or environments. Modern performance testing tools can be classified as follows:
* Real-world testing: testing using real applications and real workload (that means testing is run on production systems). This is best option for performance testing, but it is too idealistic. Also we have to evaluate performance  **before** we comission production system (that is called capacity planning).
* Simulated workload - synthetic workload which is simulates real workload as closely as possible (i.e. HP LoadRunner, Sun FileBench)
* Microbenchmarks - synthetic test which is intended to test single subsystem (like disk,  cpu) in very simple manner. Classical example of microbenchmark utility is Unix dd which sequentally writes data to disk/on filesystem. 

vPerfGenerator mixes all of this approaches:  
1. Information on performance is taken from production systems and represented as set of time series of requests  
2.  Based on these time series, vPerfGenerator creates workload on real applications (like PostgreSQL or some system) or simulates it using micro-benchmarks depending on what data was collected on first step
3. vPerfGenerator creates set of monitoring reports that can be used for further performance analysis  

## Architecture

Dataflow for vPerfGenerator is shown on this picture:    
![Architecture](http://funkyimg.com/u2/2711/579/415543vperfgenerator-arch.png)

vPerfGenerator architecture has three major parts:
*  Server that manages experiments and provides various user interfaces (Web-UI, CLI)
*  Loader agent that runs on testing system or on client system (for experiments involving network client system should be split from testing system)
*  Monitor agent that runs on testing system and collects monitoring reports

Agents are written on C, while Server is written on Scala. Agents are communicating with Server using [[JSON-TS]] protocol. To support multiple types of workload and monitoring abilities, vPerfGenerator agents are modular. When agent starts, it loads all available modules from MODPATH which are actually shared libraries and registers them.

Proposed architecture allows vPerfGenerator to be used as long-term experimental environment comparing with [MOSBENCH](http://pdos.csail.mit.edu/mosbench/) for example, that it also modular and multi-agent but is dedicated for MIT experiment and requires a lot of Python coding to be reused for another experiment.

### vPerfGenerator server

Unlike most benchmarks that require manual configuration of test environments, vPerfGenerator has central point for management of entire expiremental environment (but still it cannot manage hypervisor or physical hosts like enterprise monitoring/management software like Oracle EM): it responsible for management of multiple agents that running in experimental environment. It uses central repository to store monitoring data, configuration and history of experiments.

### Loader agent

Key part of vPerfGenerator is tsload loader that generates workload on testing system. It may be run as daemon, then it connects to vPerfGenerator server instance and receives tasks from or as standalone application, then all configuration is read from files (in JSON format). 

After _workload_ configuration is received (from server of files), agent prepares environment (i.e. allocating system resources), than notifies server that it is ready to start workloads. After confirmation is received, agent runs requests until time serie associated with workload is not ends or explicit ending of experiment is requested. 

Workload is run in thread pool, that means that requests are executing concurrently according to _multithread coefficent_ (it provided with the rest of workload configuration). All time is split into small amounts of time called _quantums_, and _time serie_ of workload is a vector, which identifies how many requests we should be executed during quantum. 

Considering all of above, workload is identified by:
* Parameters of workload
  * Request parameters describe all requests that will be executed. They are not varying during experiment, but you can run two workload simultaneously with different request parameters
  * Technical parameters describe what system resources are involved in experiment: i.e. names of network interfaces
* Parameters for thread pool including multithread coefficent and quantum length
* Time serie of workload

Sets of parameters and it's possible values are provided by modules. For example here is parameters for dummy module (used for testing):
<table>
<tr><th>type</th><th>name</th><th>data type</th><th>range</th><th>description</th></tr>
<tr><td>Request</td><td>filesize</td><td>size</td><td>1 byte - 1 Tb</td><td>Size of file which would be benchmarked</td>
<tr><td>Request</td><td>blocksize</td><td>size</td><td>1 byte - 16 Mb</td><td>Size of block which would be used</td></tr>
<tr><td>Technical</td><td>path</td><td>string</td><td>len &lt; 512</td><td>Path to file</td></tr>
<tr><td>Request</td><td>test</td><td>stringset</td><td>read, write</td><td>Benchmark name</td></tr>
<tr><td>Technical</td><td>sparse</td><td>bool</td><td></td><td>Allow sparse creation of file</td></tr></table>

See also [[Workload parameters]]

### Monitor agent

Monitor is completely independent from loader, but obviously it should be run on testing system. It collects various statistics from system, and sends it to server in on-demand manner. It is modular like tsload (moreover, it will use same routines for loading modules). 

Each module provides _monitoring schema_ about what information and how can be collected. Then user chooses required monitors for experiment, and they run until experiment finishes. Server stores monitor data into its repository, and may export this information to various tools like Rweb. 