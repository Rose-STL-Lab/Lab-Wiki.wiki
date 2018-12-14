# Install CUDA on roselab servers
This document describes how to install the latest version of CUDA (currently 10.0).

## 1. Getting installation files
The download page is here [https://developer.nvidia.com/cuda-downloads](https://developer.nvidia.com/cuda-downloads)

### 1.1 Selecting the correct version
Select the installation options for your machine. For the roselab servers 1-4, the OS information is  
Linux  
x86_64  
Ubuntu  
18.04

To get the OS version for another Linux machine, run
`lsb_release -a`  
this should return something like
>No LSB modules are available.  
>Distributor ID: Ubuntu  
>Description:    Ubuntu 18.04.1 LTS  
>Release:    18.04  
>Codename:   bionic  


There will be several installation options. I have had the best results with **runfile**. Select **runfile** to reveal the download link. You should see something like this:  
![Installation options](https://raw.githubusercontent.com/wiki/Rose-ML-Lab/Lab-Wiki/images/cudainstall.png)

### 1.2 Downloading installation file
Right click the "Download (xx GB)" icon and click "Copy Link Location" to save the link to your clipboard

to download the file to the machine on which you are installing, run 
`wget <the link you copied>`  

For example, 
`wget https://developer.nvidia.com/compute/cuda/10.0/Prod/local_installers/cuda_10.0.130_410.48_linux`

## 2. Installing other libraries and dependencies
Before installing CUDA, run the following commands to update other libraries and dependencies  
`sudo apt-get update`   
`sudo apt install curl`    
``sudo apt-get install build-essential gcc g++ make binutils linux-headers-`uname -r` ``

## 3. Installing CUDA
### 3.1 install CUDA 
`sudo sh cuda_10.0.130_410.48_linux-run`. 
If you are installing a different version make sure you are calling the correct one. Follow the prompts. Default values/yes can be chosen for everything (**WARNING: this is not the case if you are trying to install an additional (different) version of CUDA than what is already installed**).

### 3.2 Update your PATH
Add these things to your `.bashrc` file:

`export PATH=/usr/local/cuda-10.0/bin${PATH:+:${PATH}}`  
`export LD_LIBRARY_PATH=/usr/local/cuda/lib64:$LD_LIBRARY_PATH`

### 3.3 Verify the installation
3.3.1 Check driver and CUDA toolkit  
`cat /proc/driver/nvidia/version`  
`nvcc -V`

3.3.2 CUDA Samples. 
During installation, you can choose to also download the samples to verify the installation. If you did this in the default location, they should be in your home directory `~/NVIDIA_CUDA-10.0_Samples`. From that directory, run `sudo make`. Once that is done after a few minutes, `cd` into `~/NVIDIA_CUDA-10.0_Samples/bin/x86_64/linux/release` and run `./deviceQuery` and `./bandwidthTest` and make sure they return "Result = PASS". You can delete the samples directory after these tests.


