## Nautilus Tutorial 
* [Quick start](https://ucsd-prp.gitlab.io/userdocs/start/quickstart/)
* [GPU pods](https://ucsd-prp.gitlab.io/userdocs/running/gpu-pods/)
* [ML/Jupyter pod tutorial](https://ucsd-prp.gitlab.io/userdocs/development/jupyterhub/) 

## Nautilus Learning Curve Notes:
* [Getting started notes](https://github.com/Rose-STL-Lab/Lab-Wiki/wiki/how-to-nautilus)
* [Data transfer using S3](https://github.com/Rose-STL-Lab/Lab-Wiki/wiki/Data-transfer-using-s3-(Nautilus)) 
* Pods running with Jupiter notebook are destroyed in 6 hrs
* Data and code dependencies can be saved in a docker image
* Batch jobs are recommended for running longer jobs without babysitting
* When specifying a GPU type you need to add the affinity definition under template/spec in the YAML file
* There is only 1 node for requesting a Tesla V100 GPU
* Attach a persistent volume to your pod for saving data and results (i.e. model torch files .pth)
* Support for nautilus is available through [rocketchat](https://element.nrp-nautilus.io/#/room/#general:matrix.nrp-nautilus.io)
* Compute resources and memory for our namespace "deep-forecast" can be tracked in this [site](https://grafana.nautilus.optiputer.net/d/85a562078cdf77779eaa1add43ccec1e/kubernetes-compute-resources-namespace-pods?orgId=1&refresh=10s&var-datasource=default&var-cluster=&var-namespace=deep-forecast)
