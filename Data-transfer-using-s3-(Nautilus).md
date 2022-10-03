# How to s3 with Nautilus?

Nautilus provides an s3 based data storage service. This is a good way to manage datasets due to easy access and fast upload/download speeds.

## Getting credentials

Request one of the nautilus admins for s3 access credentials by sending them a request in DM chat. Documentation for accessing the chat can be found [here](https://ucsd-prp.gitlab.io/userdocs/start/contact/).

You will receive *access_key* and *secret_key.* Save these securely.

## Setting up AWS Command Line

If you do not have aws command line tools set up do so using steps 1-3. If you already have aws command line tools set up you can skip to step 4.
1. Install awscli 

    pip install awscli

2. If it does not exist, create folder ~/.aws
3. In  ~/.aws create 2 files, config and credentials
4. Populate / append the credentials file with

    [prp]
    aws_access_key_id = <your_access_key>
    aws_secret_access_key = <your_secret_key>

5. Populate / append the config file with

    [profile prp]
    s3api =
        endpoint_url = https://s3-west.nrp-nautilus.io
    [plugins]
    endpoint = awscli_plugin_endpoint

6. Install plugin endpoint support 

    pip install awscli-plugin-endpoint

Nautilus s3 documentation available [here](https://ucsd-prp.gitlab.io/userdocs/storage/ceph-s3/)

## Basic commands

**List all buckets under your ownership**

    aws s3api list-buckets --profile prp

**Create a new bucket**

    aws s3api create-bucket --bucket <bucket_name> --profile prp

**List all objects in a bucket**

    aws s3api list-objects --bucket <bucket_name> --profile prp

**Put a file in a bucket**

    aws s3api put-object --body <local_path_to_file> --bucket_name <bucket_name> --key <path_in_bucket_to_copy_to> --profile prp

**Get a file from a bucket**

    aws s3api get-object --bucket <bucket_name> --key <path_in_bucket_to_copy_from> --profile prp <local_path_to_created_file>

Detailed documentation about s3api commands can be found [here](https://docs.aws.amazon.com/cli/latest/reference/s3api/index.html)