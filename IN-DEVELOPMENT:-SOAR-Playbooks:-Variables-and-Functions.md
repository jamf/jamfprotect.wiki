## Common Variables in our SOAR playbooks
There are some variables that are set and are key for functions across the scripted SOAR playbooks in this repository, such as:
* analyticEA
* IRSupportDIR
* artefactAcqusition
* artefactBackup
* moreJamfPro
* notifyUser

Please see below for a detailed breakdown of their purpose, their defaults and proposed configuration.

### analyticEA
This variable is used to identify the file created by Jamf Protect as a result of the 'Add to Jamf Pro Smart Group' Analytic action.

The value of this variable must match the value specified in the field of this action in order for the workflow to reset successfully after running, otherwise the device will stay a member of the Jamf Pro Smart Group and the workflow is likely to execute again unexpectedly next time the integration is invoked.

### IRSupportDIR
This variable is used to define the location of resources used for these incident response workflows.  This includes:
* resource files for the end-user notification function, such as the IBM Notifier.app and logo files
* the parent directory for the artefact backup save location, created and/or used when artefact backups are enabled

The IRSupportDIR is defaulted to /Library/Application Support/IRSupport but may be specified to any location that is writeable through a Jamf Pro Policy and script.

If using either end-user notifications or artefact backups it is recommended to create this directory on endpoints ahead of time but if a workflow runs that requires the directory and it doesn't already exist, it will be created (although files such as those needed for end-user notification will not be created and must be pre-staged).

It is recommended to restrict access to this directory from end-users by default.


### artefactAcqusition


### artefactBackup


### moreJamfPro


### notifyUser


## 

## Common Functions in our SOAR Playbooks

There are many functions that are commonplace in the scripted SOAR playbooks in this repository, such as:
* Capture alert
* Artefact acquisition (uploading of files to an AWS S3 bucket)
* Artefact backup
* End-user notification
* Call additional Jamf Pro Policy

Please see below for a detailed breakdown of each function's expected behaviour and required configuration.

### Capture Alert
Some SOAR playbook scripts leverage alert data captured from the macOS Unified Log in order to achieve their purpose.  The function itself has no required configuration but Jamf Protect must be configured to permit logging of this data by the agent to the Unified Log, whereby it can be filtered and captured.

**Requirements:**
* The _Plan_ set for the endpoint must have the _Log Level_ setting configured to _Warning_
  * Please note that choosing any log level of Warning or higher (the default is Info) will cause summary information about the alert event to be logged to the macOS Unified Log whereby it can be accessed by any user or process on the system
  * **Setting Log Level to higher than Warning is unnecessary and may result in sensitive information being exposed on the endpoint and customers should do so at their own discretion and risk**
* The _Action_ set for the endpoint (via a Plan) must have the _Local Console Logging_ setting _enabled for Alerts_


### Artefact Acquisition
The default method of artefact acquisition from endpoints used in these playbooks is an upload mechanism to an AWS S3 bucket using the AWS CLI.  This was chosen due to simplicity, security in function as well as the prevalence of this service within business environments.  

Documentation, installation instructions and download links for the AWS CLI can be found [here](https://aws.amazon.com/cli/).

**Requirements:**
* The AWS CLI must be installed and available on the endpoint at the default location: `/usr/local/bin/aws`
* The required S3 bucket information and authorisation key data for the upload must be specified in the configuration area of the playbook script
  * $s3Bucket = S3 bucket name
  * $s3BucketRegion = S3 bucket region (e.g., us-east-1)
  * $s3AccessKeyID = IAM User Access Key ID
  * $s3SecretKey = IAM User Secret Key

Because these values are provided down to the endpoint as part of a Jamf Pro Policy and Script object **it is absolutely recommended to implement appropriate security controls made available with IAM and documented by the vendor.**  An extensive list of these recommendations can be found [here.](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html#rotate-credentials)

Some recommended security controls include but are not limited to:
* Create an  IAM user and access key credentials specifically for this purpose, **do not reuse another IAM user**
* Do not share or re-use the access key credentials elsewhere
* Rotate the access key credentials regularly
  * AWS has published this workflow for automatically rotating keys: https://docs.aws.amazon.com/prescriptive-guidance/latest/patterns/automatically-rotate-iam-user-access-keys.html
* Assign user permissions via managed policy using least required privilege
  * Permit **upload** actions only
  * Permit **access to only the specific S3 bucket** designated for this purpose
* Where practical, include policy conditions such as restricting file types permitted to upload (https://aws.amazon.com/premiumsupport/knowledge-center/s3-allow-certain-file-types/)
  * By default playbook scripts in this repository will compress files into the **.tar.gz** format

An example IAM managed policy for permitting only upload actions with specified file types to a specific S3 bucket can be found [here](https://aws.amazon.com/premiumsupport/knowledge-center/s3-allow-certain-file-types/).