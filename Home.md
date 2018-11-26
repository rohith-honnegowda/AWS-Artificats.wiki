Welcome to the AWS-Artificats wiki!

# Create EC2 instance and sending out a message using SNS(Simple Notification Service) And also creating buckets on S3

Steps to achieve the above:
1. Start by creating an EC2 instance on AWS, on the last step of creation, you will need to download a .pem file which would be required to log into the instance. 
2. We would need to chmod the file with permissions of 400 to be able to use it, the command is as follows, "chmod 400 EC2_lab.pem"
3. After that we will log into the instance using SSH the command is "ssh -i "EC2_lab.pem" ec2-user@ec2-100-26-183-119.compute-1.amazonaws.com"

4. Commands to list and create S3 buckets, before we run any commands we will need to run aws configure, basically trying to figure out which region we are trying to access
    a) aws dynamodb list-tables
    b) aws s3 ls
    c) aws s3 mb s3://my-bucket-name
    d) aws s3 ls -- this should now list the bucket just created

5. Next step is to use the SNS to send a message out, for this we would need to install boto3 python library, which we can do as follows using pip

"sudo pip install boto3"

And then log into the python console and then the following commands

>>> import boto3
>>> sns = boto3.client('sns')
>>> phone_number = '+14144693229'
>>> sns.publish(Message='Hi from EC2', PhoneNumber=phone_number)
{'ResponseMetadata': {'RetryAttempts': 0, 'HTTPStatusCode': 200, 'RequestId': '9fc23c71-ab0e-5027-801b-681704475454', 'HTTPHeaders': {'x-amzn-requestid': '9fc23c71-ab0e-5027-801b-681704475454', 'date': 'Wed, 14 Nov 2018 23:17:29 GMT', 'content-length': '294', 'content-type': 'text/xml'}}, u'MessageId': '5dcf7d15-fd27-5ca2-9b94-2973526e38d1'}

This would send out a message to the cell phone number specified

