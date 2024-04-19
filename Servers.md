## [CloudBank](https://www.cloudbank.org/) (Recommended for Summer Interns)
- Contact Rose to request an account with your UCSD email
- Logging to CloudBank with the UCSD account 
- Recommended machine to spend credit on: A100-Azure or A10-AWS
- Speed of GPU:
  - A10 is about 1.8x speed of 2080Ti
  - A100 is about 4.7x.
  - V100 is about 1.34x.
  - T4, P4, K80, P100 are all < 0.5x and could not be recommended
- You may freely request 4xA10 or 1xA100, depending on their ML workloads. Before the deadline / ready for batch running, You may request 4xA100. 
- [AWS](https://federation-proxy.cloudbank.org/aws)
- [GCP](https://federation-proxy.cloudbank.org/gcp) 

## Access UCSD CSE Shared server
- Fill the [Google form](https://forms.gle/CmyDHJAwnJXw83799) to request an account
- Contact Zihao Zhou or CSE-Help for technical help
- Monitor usage at https://[north/south/west/east].ucsd.edu/grafana

## Access UCSD RoseLab Server
- Fill the [Google form](https://docs.google.com/forms/d/e/1FAIpQLSdKIzsrn1DulFZEW8esUrMVuYtKyMMxax1foBDrDM7OqMb58A/viewform?usp=pp_url) to request an account
- See https://roselab1.ucsd.edu/ for navigation
- See https://rose-stl-lab.github.io/ for documentation

## Connectivity to UCSD CSE server
- UCSD CSE server is accessible under UCSD intranet
- You may connect the server in three ways:
  1. First `ssh ubuntu@roselab1.ucsd.edu -p 10000` and then ssh to the server; See Slack-server for the private key
  2. Connect to UCSD VPN; See [here](https://blink.ucsd.edu/technology/network/connections/off-campus/VPN/) for the instruction
  3. Connect the [VMess](https://github.com/XTLS/Xray-core) proxy; See Slack-server for the link
- The server is restricted to access a few domains, excluding github.com and docker.io

- To connect to Github or other outside sites on the shared servers:
1. Add to your shell start-up script (enable http(s) proxy)

```
export http_proxy='http://localhost:1080/'
export https_proxy='http://localhost:1080/'
```

2. Setup in git global settings

```
git config --global http.proxy 127.0.0.1:1080
git config --global https.proxy 127.0.0.1:1080 
```

3. Add a line to `~/.ssh/config` (enable ssl proxy)

```
Host github.com
  ...
 ProxyCommand nc -X connect -x 127.0.0.1:1080 %h %p
```

4. In Jupyter notebook, use magic command

```
%env http_proxy http://localhost:1080/
%env https_proxy https://localhost:1080/
```

## Access UCSD Nautilus Clusters [Preferred]
- Create an account with [Nautilus](https://portal.nrp-nautilus.io/)
- Use your AD account if you are currently a UCSD student
- Specify roseyu as your faculty sponsor
- Contact Rose for namespace

### How to Nautilus?
- Recommended start for Nautilus is via the [Toolbox](https://github.com/Rose-STL-Lab/Zihao-s-Toolbox)
    * Instead of creating pod config and build image manually, let the Toolbox automate the creation of environment and batch running experiments for you.
- Student contributed [doc](https://github.com/Rose-STL-Lab/Lab-Wiki/wiki/how-to-nautilus): Common bugs, persistent storage, useful links, debugging tips. Please add if you figured something out!
- Image with useful development packages (e.g. PyTorch, Tensorflow, Numpy, etc):
    * `image: gitlab-registry.nrp-nautilus.io/r2zheng/torch-tf`
- [Data transfer using S3](https://github.com/Rose-STL-Lab/Lab-Wiki/wiki/Data-transfer-using-s3-(Nautilus)) 
- [Dashboard](https://grafana.nrp-nautilus.io/d/dRG9q0Ymz/k8s-compute-resources-namespace-gpus?orgId=1&refresh=30s&var-namespace=spatiotemporal-decision-making) to monitor compute resources and memory use. 

## Access [NERSC](https://www.nersc.gov/) 
- Ask Rose for access to Lawrence Berkeley National Lab facilities
- Create an account following the instruction sent to your email 
- Log in to [IRIS](https://iris.nersc.gov/login) to manage your programs

### How to NERSC?

See this set of docs and scripts and tips that are useful for using NERSC: [https://github.com/Rose-STL-Lab/salva-docs-and-utils/tree/main/servers/nersc](https://github.com/Rose-STL-Lab/salva-docs-and-utils/tree/main/servers/nersc)

## Access SDSC 
- Create an account with [XSEDE](https://portal.xsede.org/user-guides)
- Specify roseyu as your faculty sponsor
- Use Bridge2/PSC for computation 
- Contact Rose to approve your username 

## Cloud Computing Resources 

- [Google Cloud Platform](https://cloud.google.com/)

- [Amazon Web Service](https://awsconsole.ucsd.edu)

## Access Northeastern roselab Clusters
- Apply for a [sponsored account](https://my.ccs.neu.edu/account/apply)
- Select Sponsored Account(Visiting Researcher, Guest) from the drop down menu.
- ssh your_username@roselab[1-6].ccs.neu.edu 
- Server Hardware Information
    * [roselab1]

## Access Northeastern Discovery Clusters
- Request an account [ITS link](https://service.northeastern.edu/tech?id=tech_service&sys_id=76f49ccbdbc3b700a37cd206ca961961)

- ssh your_username@login.discovery.neu.edu

- [User Guide](https://cpb-us-w2.wpmucdn.com/express.northeastern.edu/dist/1/43/files/2019/08/GettingStartedGuide-1.pdf)


 ## Setup Environment
- Installing CUDA on lab servers [[documentation|install_cuda]]  

- Setting up Python environments: [[tips|python_env]]

- Installing tensorflow-gpu through conda : [tips](https://www.pugetsystems.com/labs/hpc/Install-TensorFlow-with-GPU-Support-the-Easy-Way-on-Ubuntu-18-04-without-installing-CUDA-1170/)


