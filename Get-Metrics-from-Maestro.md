#### Method 1: Get Metrics from Maestro 

**Scope:** This functionality is used for retrieving the ungrounded and unlabeled metrics from Maestro orchestrator. By ungrounded we refer to the name of the metrics without the information of the instantiated application graph while by unlabeled we refer at the fact that the metrics are not followed by any dimension.

**REST - API:** <http://212.101.173.35/ocpu/library/Physiognomica/R/getMaestroPrometheusMetrics>

**POST parameters :** prometheous_metrics_per_graph 

**Parameter Explanation**

**prometheous_metrics_per_graph**: refers to the API where maestro returns a json with all available metrics along with their friendly name. prometheous_metrics_per_graph follow the following format : http://{maestro_ip:maestro_port}/api/v1/external/applicationInstance/{graph_instance_id}/metrics

An example of such a call:
```
curl 'http://212.101.173.35/ocpu/library/Physiognomica/R/getMaestroPrometheusMetrics'  -d "prometheous_metrics_per_graph='http://212.101.173.70:8080/api/v1/external/applicationInstance/stiHzFchQQ/metrics'"
```
The result of such a call is a set of urls that contail the result of the algorithm execution:
```
/ocpu/tmp/x0c11a5af2e80e7/R/.val
/ocpu/tmp/x0c11a5af2e80e7/R/getMaestroPrometheusMetrics
/ocpu/tmp/x0c11a5af2e80e7/stdout
/ocpu/tmp/x0c11a5af2e80e7/source
/ocpu/tmp/x0c11a5af2e80e7/console
/ocpu/tmp/x0c11a5af2e80e7/info
/ocpu/tmp/x0c11a5af2e80e7/files/DESCRIPTION
```
