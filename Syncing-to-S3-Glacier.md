# Sync to S3 Glacier
I use [this command](https://github.com/davidcharlesweber/ScriptsAndSnippets/blob/main/scripts/s3sync.sh) to sync a local directory to [S3 Glacier Deep Archive](https://aws.amazon.com/blogs/aws/new-amazon-s3-storage-class-glacier-deep-archive/).

Please note, this is not meant to be comprehensive.

## Things you care about
* Make sure that you secure your buckets. Nothing should ever be public
* Glacier Deep Archive is cheap. ~$1/month per terabyte. But if you ever need your data you may have to wait up to 2 days to get it! You will also be charged for the download. See pricing details [here](https://aws.amazon.com/s3/pricing/). Please click the tabs for Data Transfer

## Getting started
You should have an AWS Account. If not [create one](https://aws.amazon.com/premiumsupport/knowledge-center/create-and-activate-aws-account/).

You do not want to use your root user. Like ever. So create yourself an admin [user](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users_create.html). This is the user you will sign in with. I highly recommend setting up [MFA](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa.html). Having a good understanding of how you access AWS resources is helpful, and a topic of much conversation. In this guide we will create another user, with programmatic access that is allowed to upload images to your bucket. Yes, the __most__ basic implementation you will have three users:
1. root
2. you
3. s3uploader
> There is a better way to handle authentication with keys that rotate automatically, or by using a Role. That is out of scope of this wiki.

## Create a bucket
[Create a bucket](https://docs.aws.amazon.com/AmazonS3/latest/user-guide/create-bucket.html)
Give this bucket a globally unique name. Something memorable like:`johns_nextcloud_backups` 
You can accept the defaults, do not make it public, go ahead and click the button for default encryption. 

## Create a user to upload to this bucket
Create a service [user](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users_create.html) with a name `johns_nextcloud_backups_uploader`. Give this user no permissions, no ability to sign in, check only the "Programmatic Access" box during creation. Save the csv file that is produced. There are two fields we need later `Access key ID` and `Secret access key` <-- Never share or expose.

Create a policy to attach to this user. It is best practice to first create an IAM Group, and attach this policy to the group. Then add your user to this group. This makes for easier rotation if you need to create another user that needs the same access, or need to recycle the service user for some reason. 
```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": [
                "s3:PutObject",
                "s3:GetObject",
                "s3:ListBucket",
                "s3:DeleteObject",
                "s3:GetBucketLocation"
            ],
            "Resource": [
                "arn:aws:s3:::PUTYOURBUCKETNAMEHERE/*",
                "arn:aws:s3:::PUTYOURBUCKETNAMEHERE"
            ]
        }
    ]
}
```

## Install AWS CLI
This is to be done on the machine you want to upload your backups from. 
In order to use `aws` in the command line you need to [install it](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html). Make sure you get v2 because sending to glacier deep archive with the sync command is new. 

Configure your `aws` cli
```
aws configure
```
Use `Access key ID` and `Secret access key` that were created for your `johns_nextcloud_backups_uploader`. You most likely created your bucket in `us-east-1`, because it's the cheapest and default. You can hit enter to accept defaults through the rest of the configuration. 

You can test your configuration with
```
aws sts get-caller-identity
```
Which will give you an output showing your `johns_nextcloud_backups_uploader` user info. You can now use `aws` in the command line to perform actions that `johns_nextcloud_backups_uploader` is allowed to do. In this case, sync some files up to s3.

## Syncing to S3
Check out the official [documentation](https://docs.aws.amazon.com/cli/latest/reference/s3/sync.html). 

Issue this command to sync
```
aws s3 sync /pathto/directory s3://mybucket --storage-class DEEP_ARCHIVE
```

To backup nightly changes add this command to your crontab
```
sudo crontab -e
```
At the bottom add:
```
0 7 * * * aws s3 sync /pathto/directory s3://mybucket --storage-class DEEP_ARCHIVE
```
Cron is in UTC. Use [this cron calculator](https://crontab.guru/#0_7_*_*_*) to figure out when/how often the command will execute. 



