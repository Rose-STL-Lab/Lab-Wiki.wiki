## [CloudBank](https://www.cloudbank.org/) (Recommended for Summer Interns)
- To request an account with your UCSD email, contact [Zihao](ziz244@ucsd.edu). You will receive a billing account link (e.g., https://www.cloudbank.org/billing-account/aws-12digits).
- Log in to CloudBank using your UCSD account and Duo authentication.
- Find the "PUBLIC CLOUD WEB CONSOLE LOGIN" button on your CloudBank dashboard and click it to log in to your assigned AWS account.
- The recommended machines to spend credit on are A100-Azure or A10-AWS.
- GPU speeds:
  - A10 is approximately 1.8 times faster than 2080Ti.
  - A100 is approximately 4.7 times faster.
  - V100 is approximately 1.34 times faster.
  - T4, P4, K80, P100 are all less than 0.5 times faster and are not recommended.
- You can freely request 4xA10 or 1xA100, depending on your ML workloads. Before the deadline or when ready for batch running, you may request 4xA100.
- Access [AWS](https://federation-proxy.cloudbank.org/aws) or [GCP](https://federation-proxy.cloudbank.org/gcp) through CloudBank.

## UCSD Nautilus Clusters [Preferred]
- Create an account with [Nautilus](https://portal.nrp-nautilus.io/)
- Use your AD account if you are currently a UCSD student
- Specify roseyu as your faculty sponsor
- Contact Rose for namespace
- [Guide to UCSD Nautilus](https://github.com/Rose-STL-Lab/Lab-Wiki/wiki/Guide-to-UCSD-Nautilus)

## UCSD CSE Shared server
- Fill the [Google form](https://forms.gle/CmyDHJAwnJXw83799) to request an account
- Contact Zihao Zhou or CSE-Help for technical help
- Monitor usage at https://[north/south/west/east].ucsd.edu/grafana
- [Guide to CSE Shared Server](https://github.com/Rose-STL-Lab/Lab-Wiki/wiki/Guide-to-UCSD-CSE-Shared-Server)

## UCSD RoseLab Server
- Fill the [Google form](https://docs.google.com/forms/d/e/1FAIpQLSdKIzsrn1DulFZEW8esUrMVuYtKyMMxax1foBDrDM7OqMb58A/viewform?usp=pp_url) to request an account
- See https://roselab1.ucsd.edu/ for navigation
- See https://rose-stl-lab.github.io/ for documentation

## Access [NERSC](https://www.nersc.gov/) 
- Ask Rose for permission to access NERSC
- Create a new user account following the [instruction](https://docs.nersc.gov/accounts/#how-to-get-a-new-user-account-in-an-existing-projectrepository)
* Select Project m3504 (for Climate) or Project m3697 (for Epidemilogiy)
- Log in to [IRIS](https://iris.nersc.gov/login) to manage your allocation

### How to NERSC?

See this set of docs and scripts and tips that are useful for using NERSC: [https://github.com/Rose-STL-Lab/salva-docs-and-utils/tree/main/servers/nersc](https://github.com/Rose-STL-Lab/salva-docs-and-utils/tree/main/servers/nersc)

## Access SDSC 
- Create an account with [XSEDE](https://portal.xsede.org/user-guides)
- Specify roseyu as your faculty sponsor
- Use Bridge2/PSC for computation 
- Contact Rose to approve your username 

## LLM API Access

To request access to lab LLM API resources, fill out the [LLM API Access Request Form](https://forms.gle/jf8ZpXeWvu4CnAtk9).

**Current credit status (as of Feb 2025):**
| Source | Status |
|--------|--------|
| AWS Bedrock (CloudBank) | Suspended — credits depleted |
| OpenAI API | ~$282 remaining |
| Google Cloud API | Credits depleted |
| Lab AWS account | TBD |

All requests require PI approval. PhD students supervised by Prof. Rose Yu are pre-approved; all others must obtain approval before submitting the form.

For questions, contact Zihao (ziz244@ucsd.edu).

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


