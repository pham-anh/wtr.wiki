[[_TOC_]]

# Get started (installation)
1. Install the Google Cloud SDK
2. install the `kubectl` command-line tool 

https://cloud.google.com/kubernetes-engine/docs/quickstart

# Log into gcloud from local shell

```shell
$ gcloud auth login

#You are running on a Google Compute Engine virtual machine.
#It is recommended that you use service accounts for authentication.

#You can run:

#  $ gcloud config set account `ACCOUNT`

#to switch accounts if necessary.

#Your credentials may be visible to others with access to this
#virtual machine. Are you sure you want to authenticate with
#your personal account?

Do you want to continue (Y/n)?  Y

#Go to the following link in your browser:

#    https://accounts.google.com/o/oauth2/auth?.......


Enter verification code: XXXXXXXXXXXXXXXXXX

#You are now logged in as [xxxxx@xxxx.xxxx].
#Your current project is [xxxxxxxx].  You can change this setting by running:
#  $ gcloud config set project PROJECT_ID
```