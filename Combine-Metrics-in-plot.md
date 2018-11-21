#### Method 4: Combine Metrics in plot

**Scope:** This functionality is used for generating a linechart between two prometheus exposed metrics. Current method shows dependency at Method 3. 

**REST - API:** <http://212.101.173.35/ocpu/library/Physiognomica/R/combinePrometheusMetrics_chained_with_correlogram>

**POST parameters :** prometheus_url, start, end, step, metrics_appendix,m1,m2,profiling_type,return_type

**Parameter Explanation**

**prometheus_url**: refers to the prometheus url where the graph metrics are exposed  
**start**: <rfc3339 | unix_timestamp> Start timestamp  
**end**: <rfc3339 | unix_timestamp> End timestamp  
**step**: <duration | float> Prometheus Query resolution step width in duration format or float number of seconds.  
**m1**: <integer> number of metric from metrics_appendix (generated file from previous execution)
**m2**: <integer> number of metric from metrics_appendix (generated file from previous execution)
**metrics_appendix**: Refers to the opencpu Session ID from previous function call. This session is a container that holds resources created from a remote function/script call (RPC). In this case execution of the current method needs the prior execution of the Method 2   
**profiling_type**: <string> The title of the linechart plot 
**return_type**: <string> Can be both plot of dataset

An example of such a call:
```
curl 'http://212.101.173.35/ocpu/library/Physiognomica/R/combinePrometheusMetrics_chained_with_correlogram'  -d "prometheus_url='http://212.101.173.70:9090'&start='2018-11-19T13:54:30.781Z'&end='2018-11-19T14:54:10.781Z'&step='5m'&metrics_appendix=x0db39378abe230&m1=12&m2=24&profiling_type='Resource Efficiency'&return_type='plot'"
```
The result of such a call is a set of urls that contain the result of the algorithm execution:
```
/ocpu/tmp/x088ecaebc05c1b/R/.val
/ocpu/tmp/x088ecaebc05c1b/R/combinePrometheusMetrics_chained_with_correlogram
/ocpu/tmp/x088ecaebc05c1b/graphics/1
/ocpu/tmp/x088ecaebc05c1b/stdout
/ocpu/tmp/x088ecaebc05c1b/warnings
/ocpu/tmp/x088ecaebc05c1b/source
/ocpu/tmp/x088ecaebc05c1b/console
/ocpu/tmp/x088ecaebc05c1b/info
/ocpu/tmp/x088ecaebc05c1b/files/DESCRIPTION

```
At graphics/1 link can be found the generated image
![linechart Example](http://212.101.173.35/Physiognomica/resourceEfficiency.png)








