# Sync to S3 Glacier
I use this command to sync a local directory to [S3 Glacier Deep Archive](https://aws.amazon.com/blogs/aws/new-amazon-s3-storage-class-glacier-deep-archive/).

## Things you care about
* Make sure that you secure your buckets. Nothing should ever be public
* Glacier Deep Archive is cheap. ~$1/month per terabyte. But if you ever need your data you may have to wait up to 2 days to get it! You will also be charged for the download. See pricing details [here](https://aws.amazon.com/s3/pricing/). Please click the tabs for Data Transfer

## Getting started
You should have an AWS Account. If not [create one](https://aws.amazon.com/premiumsupport/knowledge-center/create-and-activate-aws-account/).

