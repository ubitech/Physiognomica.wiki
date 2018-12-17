Fisiognomica is a novel data Analytics Profiler of metrics comming from promentheus monitoring engine.   
It is an R package that supports a set of functions as presented at the wiki page. The supported funtions are available for execution via an opencpue server. Physiognomica functions can be execute both by R or via opencpu API. Physiognomica functions can be both triggered as separate analysis services or as a analisis fucntion chain. Physiognomica analisis functions can be registered at cloud-apps-profiler project platform or can be used separately.

#### Supported Analysis chain:
[[https://github.com/ubitech/Physiognomica/blob/master/images/functionchaingeneric.png]]

#### Supported Analysis results
Following are presented some analysis results.

| Analysis Service  | Description  | Result |
| ------------- | ------------- | ------------- |
| correlogram | generation of  correlogram with all high significant (positive and negative) correlation between the retrieved metrics from prometheus for a spesific application graph | [[https://github.com/ubitech/Physiognomica/blob/master/images/correlogram.png]] |
| chord diagram | generation of  chord diagram with all high significant (positive and negative) correlation between the retrieved metrics from prometheus for a spesific application graph | [[https://github.com/ubitech/Physiognomica/blob/master/images/mychordExample.png]]|
| linear regression |calculation and representation of the linear or multilinear regression model for two or more aplication graph metrics |[[https://github.com/ubitech/Physiognomica/blob/master/images/resourceefficiency.png]]||
