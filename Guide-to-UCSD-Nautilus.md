# How to nautilus


## Recommended Start
Instead of creating pod config and build image manually, let the Toolbox automate the creation of environment and batch running experiments for you.
- Zihao's [Toolbox](https://github.com/Rose-STL-Lab/Zihao-s-Toolbox)

- Select an appropriate [Docker](https://www.docker.com/) image. Ideally, you would pick an image that has the tools you need for your research, but this is not always going to be easy to find. You can explore pre-existing Docker images on [Docker Hub](https://hub.docker.com/) and find something that works best for you. A reasonable starting point could be the `pytorch/pytorch:2.11.0-cuda12.8-cudnn9-devel` image, which has CUDA 12.8 and PyTorch pre-installed. You can always install additional packages for your project through the startup-script when you configure your job config files.
 
## Official Tutorial
A quick (but maybe not optimal?) way to get started on nautilus. do these first.

* [Quick start](https://nrp.ai/documentation/)
* [GPU pods](https://nrp.ai/documentation/userdocs/running/gpu-pods/)
* [ML/Jupyter pod tutorial](https://nrp.ai/documentation/userdocs/jupyter/jupyter-pod/) 
* [Very responsive IT support](https://element.nrp-nautilus.io/#/room/#general:matrix.nrp-nautilus.io)

## Data Transfer
We recommend using S3 to transfer data to Nautilus, see
   [Nautilus data transfer using S3](https://github.com/Rose-STL-Lab/Lab-Wiki/wiki/Data-transfer-using-s3-(Nautilus)) 

## Performance Monitoring 

Use the [Dashboard](https://grafana.nrp-nautilus.io/d/dRG9q0Ymz/k8s-compute-resources-namespace-gpus?orgId=1&refresh=30s&var-namespace=spatiotemporal-decision-making) to monitor compute resources and memory use. 

## Nautilus Learning Curve Notes:
* Pods running with Jupiter notebook are destroyed in 6 hrs
* Data and code dependencies can be saved in a docker image
* Batch jobs are recommended for running longer jobs without babysitting
* When specifying a GPU type you need to add the affinity definition under template/spec in the YAML file
* There is only 1 node for requesting a Tesla V100 GPU
* Attach a persistent volume to your pod for saving data and results (i.e. model torch files .pth)
* Support for nautilus is available through [rocketchat](https://element.nrp-nautilus.io/#/room/#general:matrix.nrp-nautilus.io)
* [Dashboard](https://grafana.nrp-nautilus.io/d/dRG9q0Ymz/k8s-compute-resources-namespace-gpus?orgId=1&refresh=30s&var-namespace=spatiotemporal-decision-making) to monitor compute resources and memory use. **important!**
​
## Pods and Jupyter Pods
If you have never used kubernetes and nautilus before, the [ml pod tutorial](https://pacificresearchplatform.org/userdocs/running/jupyter/) is a good way to start. Following through is a good way to learn basic commands and debugging techniques.
​

Pods exist for 6 hours only, and will automatically shut down afterwards (you can't retrieve data from terminated pods). They are good for quick tasks and proof-of-concept runs. 
​
## Jobs
​
Jobs are useful for heavier tasks. 


[This](https://nrp.ai/documentation/userdocs/running/jobs/) tutorial guides you through running a batch job with code in a gitlab repo. Unlike github there isn't a size limit, so you could even dump your dataset in the gitlab repo if the dataset is small, to save you some trouble.   
​
I usually use this image:
​

`gitlab-registry.nautilus.optiputer.net/prp/jupyter-stack/tensorflow`
​

and install packages either via `conda` or a `pip install -r requirements.txt`.
​
​
### Debugging tips 
​
If your job/pod fails (or can't be created) it might be stuck in different places. Here are some debugging commands that I find useful. 
​
```
kubectl describe jobs/<JOB NAME>    # job creation errors
kubectl describe pods <POD NAME>    # pod creation errors
kubectl logs --tail=20 <POD NAME>   # last x lines of the pod's stdout, pod-level failures
```
​
​
if the cluster is complaining about access when you download or install things, adding these lines to the `spec` section in your yaml file might help.
​
```
securityContext:
        runAsUser: 1000
        runAsGroup: 1000
        fsGroup: 1000
```
​
remember to [monitor](https://pacificresearchplatform.org/userdocs/running/monitoring/) your resource usage. If your resource utilization is too low (1) there might be some problem with your code and (2) you won't be able to create new pods/jobs for a little while. 
​
## Persistent storage
[Posix](https://pacificresearchplatform.org/userdocs/storage/ceph-posix/) is the easiest way to have persistent storage in nautilus. Having a `ReadWriteMany` volume is handy for saving data, code, and logs. 
​
My `pvc.yaml` looks like this:
​
```
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: <NAME>
spec:
  storageClassName: rook-cephfs 
  accessModes:
  - ReadWriteMany
  resources:
    requests:
      storage: 40Gi
```
​
And then you can open a pod (like in the documentation page) to move stuff in, and attach it to your job/pods. I found copying, moving, or deleting files in the volume to be quite slow, so I'd say do your processing before moving them into the volume. 

-- 07/27/2021 sophiasun@eng.ucsd.edu 


## SHM Pytorch Issue
There is a chance that there can be shared memory limit issues with Pytorch when data sizes are large. To avoid this, point the `/dev/shm` volume to the memory. Below is a part of a dummy `.yaml` file. Add the lines at proper places in your file.

```
spec:
  volumes:
  - name: dshm
    emptyDir:
      medium: Memory
  containers:
  - image:  image-name #specify your image name here
    volumeMounts:
      - mountPath: /dev/shm
        name: dshm
```

This approach, however, will cause the shared memory limit to half of the total RAM allotted.

-- 04/11/2022 rpatil@ucsd.edu