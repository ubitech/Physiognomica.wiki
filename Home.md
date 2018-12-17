# Physiognomica
Fisiognomica is a novel data Analytics Profiler of metrics comming from promentheus monitoring engine.   
It is an R package that supports a set of functions as presented at the wiki page. The supported funtions are available for execution via an opencpue server. Physiognomica functions can be execute both by R or via opencpu API. Physiognomica functions can be both triggered as separate analysis services or as a analisis fucntion chain. Physiognomica analisis functions can be registered at cloud-apps-profiler project platform or can be used separately.

#### Supported Analysis chain:
<img src="/images/functionchaingeneric.png">

#### Prerequisites:
1. R Project for Statistical Computing mininum version (R version 3.4.4 (2018-03-15))
https://www.r-project.org/
1. Opencpu API for Embedded Scientific Computing
https://www.opencpu.org/
```
# Requires Ubuntu 18.04 (Bionic) or 16.04 (Xenial)
sudo add-apt-repository -y ppa:opencpu/opencpu-2.1
sudo apt-get update 
sudo apt-get upgrade

# Installs OpenCPU server
sudo apt-get install -y opencpu-server
# Done! Open http://yourhost/ocpu in your browser

# Optional: installs rstudio in http://yourhost/rstudio
sudo apt-get install -y rstudio-server 
```

#### Supported Analysis results
Following are presented some analysis results.

| Analysis Service  | Description  | Result |
| ------------- | ------------- | ------------- |
| correlogram | generation of  correlogram with all high significant (positive and negative) correlation between the retrieved metrics from prometheus for a spesific application graph | <img src="/images/correlogram.png" width="300"> |
| chord diagram | generation of  chord diagram with all high significant (positive and negative) correlation between the retrieved metrics from prometheus for a spesific application graph | <img src="/images/mychordExample.png" width="300"> |
| linear regression |calculation and representation of the linear or multilinear regression model for two or more aplication graph metrics | <img src="/images/resourceefficiency.png" width="300"> |
