#### Method 1: Generate Chord Diagrams

**Scope:** This functionality is used for retrieving a chord diagram with all high significant (positive and negative) correlation between the retrieved metrics from prometheus. The result of such a call are three chord diagrams. One depicts only  positive and highly significant relation between metrics. The second depicts only negative  and highly significant relation between metrics and the third presents all in absolute values. Analysis service also returns an html with the embedded information about the metric appendix and the chord diagrams.  Current method shows dependency at Method 2. 

**REST - API:** <http://212.101.173.35/ocpu/library/Physiognomica/R/getChordDiagram>

**POST parameters :** prometheus_url, start, end, step, metrics_list

**Parameter Explanation**

**prometheus_url**: refers to the prometheus url where the graph metrics are exposed  
**start**: <rfc3339 | unix_timestamp> Start timestamp  
**end**: <rfc3339 | unix_timestamp> End timestamp  
**step**: <duration | float> Prometheus Query resolution step width in duration format or float number of seconds.  
**metrics_list**: Refers to the opencpu Session ID from previous function call. This session is a container that holds resources created from a remote function/script call (RPC). In this case execution of the current method needs the prior execution of the Method 2   

An example of such a call:
```
curl 'http://212.101.173.35/ocpu/library/Physiognomica/R/getChordDiagram'  -d "prometheus_url='http://212.101.173.70:9090'&start='2018-12-14T14:00:30.781Z'&end='2018-12-14T15:00:10.781Z'&step='5m'&metrics_list=x0db39378abe230"
```
The result of such a call is a set of urls that contain the result of the algorithm execution:
```
/ocpu/tmp/x0735c50347dc86/R/.val
/ocpu/tmp/x0735c50347dc86/R/getChordDiagram
/ocpu/tmp/x0735c50347dc86/stdout
/ocpu/tmp/x0735c50347dc86/warnings                                                                                                  
/ocpu/tmp/x0735c50347dc86/source
/ocpu/tmp/x0735c50347dc86/console
/ocpu/tmp/x0735c50347dc86/info
/ocpu/tmp/x0735c50347dc86/files/DESCRIPTION
/ocpu/tmp/x0735c50347dc86/files/index.html
/ocpu/tmp/x0735c50347dc86/files/metrics_appendix_simple.csv
/ocpu/tmp/x0735c50347dc86/files/metrics_appendix.csv
/ocpu/tmp/x0735c50347dc86/files/mychordNegative.html
/ocpu/tmp/x0735c50347dc86/files/mychordPositive.html

```
At the html links can be found the relevant chord diagrams. For example:  
[[https://github.com/ubitech/Physiognomica/blob/master/images/mychordExample.png]]  
while at metrics_appendix.csv contains the mapping between the metrics friendly name and the short names that appear at the chord diagram html page
