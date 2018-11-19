#### Method 2: Enrich Maestro Prometheus Metrics With Dimensions

**Scope:** This functionality is used for enriching a set metrics with the available dimensions that are created within Prometheus by netdata.

**REST - API:** <http://212.101.173.35/ocpu/library/Physiognomica/R/enrichMaestroPrometheusMetricsWithDimensions>

**POST parameters :** prometheus_url , MyData

**Parameter Explanation**

**prometheus_url**: refers to the prometheus url where the graph metrics are exposed
**MyData**: Refers to the opencpu Session ID from previous function call. This session is a container that holds resources created from a remote function/script call (RPC). In this case execution of the current method needs the prior execution of the Method 1 (note:name of parameter should change)

An example of such a call:
```
curl 'http://212.101.173.35/ocpu/library/Physiognomica/R/enrichMaestroPrometheusMetricsWithDimensions'  -d "prometheus_url='http://212.101.173.70:9090'&MyData=x0c11a5af2e80e7"
```
The result of such a call is a set of urls that contain the result of the algorithm execution:
```
/ocpu/tmp/x0ec5d14e4079f5/R/.val
/ocpu/tmp/x0ec5d14e4079f5/R/enrichMaestroPrometheusMetricsWithDimensions
/ocpu/tmp/x0ec5d14e4079f5/stdout
/ocpu/tmp/x0ec5d14e4079f5/source
/ocpu/tmp/x0ec5d14e4079f5/console
/ocpu/tmp/x0ec5d14e4079f5/info
/ocpu/tmp/x0ec5d14e4079f5/files/DESCRIPTION
```


curl 'http://212.101.173.35/ocpu/library/Physiognomica/R/enrichMaestroPrometheusMetricsWithDimensions'  -d "prometheus_url='http://212.101.173.70:9090'&MyData=x0c11a5af2e80e7"

