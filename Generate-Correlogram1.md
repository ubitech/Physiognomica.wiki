#### Method 3: Generate Correlogram

**Scope:** This functionality is used for generating a correlogram with all statistical significant correlations between a set of metrics retrieved by Prometheus monitoring engine. Current method shows dependency at Method 2. 

**REST - API:** <hhttp://212.101.173.35/ocpu/library/Physiognomica/R/getCorrelogram>

**POST parameters :** prometheus_url, start, end, step, metrics_list

**Parameter Explanation**

**prometheus_url**: refers to the prometheus url where the graph metrics are exposed  
**start**: <rfc3339 | unix_timestamp> Start timestamp  
**end**: <rfc3339 | unix_timestamp> End timestamp  
**step**: <duration | float> Prometheus Query resolution step width in duration format or float number of seconds.  
**metrics_list**: Refers to the opencpu Session ID from previous function call. This session is a container that holds resources created from a remote function/script call (RPC). In this case execution of the current method needs the prior execution of the Method 2   

An example of such a call:
```
curl 'http://212.101.173.35/ocpu/library/Physiognomica/R/getCorrelogram'  -d "prometheus_url='http://212.101.173.70:9090'&start='2018-11-19T13:54:30.781Z'&end='2018-11-19T14:54:10.781Z'&step='5m'&metrics_list=x0db39378abe230"
```
The result of such a call is a set of urls that contain the result of the algorithm execution:
```
/ocpu/tmp/x043afbe6f7648b/R/.val
/ocpu/tmp/x043afbe6f7648b/R/getCorrelogram
/ocpu/tmp/x043afbe6f7648b/graphics/1
/ocpu/tmp/x043afbe6f7648b/stdout
/ocpu/tmp/x043afbe6f7648b/warnings
/ocpu/tmp/x043afbe6f7648b/source
/ocpu/tmp/x043afbe6f7648b/console
/ocpu/tmp/x043afbe6f7648b/info
/ocpu/tmp/x043afbe6f7648b/files/correlogram.svg
/ocpu/tmp/x043afbe6f7648b/files/DESCRIPTION
/ocpu/tmp/x043afbe6f7648b/files/metrics_appendix.csv
```
At correlogram.svg link can be found the generated image
![correlogram Example](http://212.101.173.35/Physiognomica/correlogram.svg)
while at the metrics_appendix.csv can be found the complete name and friendly names of the metrics that participate at the correlogram.







