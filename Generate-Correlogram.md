#### Method 1: Generate Correlogram

**Scope:** This functionality is used for retrieving a correlogram with all high significant (positive and negative) correlation between the retrieved metrics from prometheus. The result of such a call is a correlogram image along with a metrics appendix where is included the full friendly names of the correlated metrics. Current method shows dependency at Method 2. 

**REST - API:** <http://212.101.173.35/ocpu/library/Physiognomica/R/getCorrelogram>

**POST parameters :** prometheus_url, start, end, step, metrics_list

**Parameter Explanation**

**prometheus_url**: refers to the prometheus url where the graph metrics are exposed  
**start**: <rfc3339 | unix_timestamp> Start timestamp  
**end**: <rfc3339 | unix_timestamp> End timestamp  
**step**: <duration | float> Prometheus Query resolution step width in duration format or float number of seconds.  
**metrics_list**: Refers to the opencpu Session ID from previous function call. This session is a container that holds resources created from a remote function/script call (RPC). In this case execution of the current method needs the prior execution of the Method 2   

An example of such a call:
```
curl 'http://212.101.173.35/ocpu/library/Physiognomica/R/getCorrelogram'  -d "prometheus_url='http://212.101.173.70:9090'&start='2018-11-16T15:00:30.781Z'&end='2018-11-16T16:00:10.781Z'&step='5m'&metrics_list=x0db39378abe230"
```
The result of such a call is a set of urls that contain the result of the algorithm execution:
```
/ocpu/tmp/x00ff1e8379d055/R/.val
/ocpu/tmp/x00ff1e8379d055/R/getCorrelogram
/ocpu/tmp/x00ff1e8379d055/graphics/1
/ocpu/tmp/x00ff1e8379d055/stdout
/ocpu/tmp/x00ff1e8379d055/warnings
/ocpu/tmp/x00ff1e8379d055/source
/ocpu/tmp/x00ff1e8379d055/console
/ocpu/tmp/x00ff1e8379d055/info
/ocpu/tmp/x00ff1e8379d055/files/DESCRIPTION
/ocpu/tmp/x00ff1e8379d055/files/metrics_appendix.csv
```
At graphics/1 link can be found the generated image
![correlogram Example](http://212.101.173.35/Physiognomica/correlogramExample.png)
while at metrics_appendix.csv contains the mapping between the metrics friendly name and the short names that appear at the correlogram image








