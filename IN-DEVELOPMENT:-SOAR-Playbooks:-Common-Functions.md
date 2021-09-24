# Common functions in our SOAR Playbooks

There are many functions that are commonplace in the scripted SOAR playbooks in this repository and each of them has been detailed below.

### Artefact Acquisition
The default method of artefact acquisition from endpoints used in these playbooks is an upload mechanism to an AWS S3 bucket using the AWS CLI.  This was chosen due to simplicity, security in function as well as the prevalence of this service within business environments.  

Documentation, installation instructions and download links for the AWS CLI can be found [here](https://aws.amazon.com/cli/).

The requirements for executing this acquisition function are:
* the AWS CLI must be installed and available on the endpoint at the default location: `/usr/local/bin/aws`
* the required S3 bucket information and authorisation key data for the upload must be specified in the configuration area of the playbook script
  * $bucket = S3 bucket name
  * $s3BucketRegion = S3 bucket region (e.g., us-east-1)
  * $s3AccessKeyID = IAM User Access Key ID
  * $s3SecretKey = IAM User Secret Key

Because these values are provided down to the endpoint as part of a Jamf Pro Policy and Script object **it is absolutely recommended to implement appropriate security controls made available in IAM in AWS**.  This may include:
* 
