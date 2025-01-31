# Installation

> [This](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) guide was used to install the command line interface for AWS.

All default settings were used, just double click to install.

# Configuration

The AWS CLI uses an API for connection services. This API uses three different measures for security:

* Access Key
* Secret Key
* Session Token

All three of these values can be found in the AWS portal under 'AWS Details'

> ![image](https://github.com/user-attachments/assets/90e2364e-04f9-42cf-a682-df3712fb2452)  
> _These values are only valid for 4 hours, update regularly._

In order to use these values for connection, run the command **`aws configure`** and input random values (just to create the directory), or create a file under **`%USERPROFILE%\.aws\credentials`** and copy the contents of the grey box from the screenshot above into the credentials file. Additionally, add your region that is found at the bottom of the details tab to the **config** file that was created in the same directory.

# Launching an Instance

To launch an instance through the AWS CLI, we will need a few things:

* Key Pair name
* Security Group name
* AMI ID

  > <img src=https://github.com/user-attachments/assets/989ee1a0-cc90-47d0-aa1e-cf89bb86a019 width=600>
  >
  > _AMI ID shown for Amazon Linux machine_

Now we can put it all together in one command:

```
aws ec2 run-instances --image-id <ami_id> --count <count> --instance-type <type> --key-name <name> --security-groups <names> --region <name>
```

These values above could have values such as the ones below.

| Image ID | Instance type | Key Name | Security Groups | Region |
| :---: | :---: | :---: | :---: | :---: |
| ami-0c614dee691cbbf37 | t2.micro | SYS360 | SYS360 | us-east-1 |

# Connection

If this command is executed successfully, a new instance should start and can be seen from the AWS console.

<img src=https://github.com/user-attachments/assets/1811654a-5c2b-4824-a959-753f329fef6e width=700>

To connect to this instance, we will need the public key file and either the public DNS name or public IP of the instance. The command to connect to the instance looks like this (as a refresher):

```
ssh -i path/to/key.pem username@<public IP/DNS>
```

![image](https://github.com/user-attachments/assets/d0214089-5a58-4b4a-b3bb-787c30d6ec32)

# Termination

To terminate an instance, we need the instance ID. This can be found by running `aws ec2 describe-instances`. Next, we can run the command `aws ec2 terminate-instances --instance-ids <id>`.

![image](https://github.com/user-attachments/assets/23fd1e5e-c6a1-4b1d-8364-8ff6941afbc7)

![{0E5419DD-87DB-45D3-93DA-0BC08A54C1FC}](https://github.com/user-attachments/assets/dc3dfdd5-6e8b-468b-9044-9df3aac2457d)


















