# Querying Specific Information From EC2

### Query instance IDs for running machines
    aws ec2 describe-instances --filters Name=instance-state-name,Values=running --query "Reservations[*].Instances[*].InstanceId" --output text

![image](https://github.com/user-attachments/assets/0c27f956-630f-4f2d-92af-e83555d71e13)

### Query instance IDs and PublicIPs from running machines
    aws ec2 describe-instances --filters Name=instance-state-name,Values=running --query "Reservations[*].Instances[*].{ID:InstanceId, PublicIP:PublicIpAddress}"

![image](https://github.com/user-attachments/assets/7e60b29f-431f-40f5-9efa-0ab6a6e83334)

### Query instance IDs and PublicIPs from running Windows machines
    aws ec2 describe-instances --filters Name=instance-state-name,Values=running Name=platform-details,Values=Windows --query "Reservations[*].Instances[*].{ID:InstanceId, PublicIP:PublicIpAddress}"

![image](https://github.com/user-attachments/assets/349d89e2-c94d-4a00-82e0-31e40e9bc752)

### References

Using filters - [link](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-instances.html#examples)

Using queries - [link](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/Using_Filtering.html#create-saved-filter-sets)
> Queries use the JMESPath format for accessing JSON-like elements: [link](https://jmespath.org/tutorial.html)

## Using RDP to Connect to Windows Instance

In order to connect to a Windows intance with RDP, we must use the Public DNS Name from the instance details in the the AWS console:

![image](https://github.com/user-attachments/assets/5690b0b8-e897-4fe3-89a3-674f9e3f655f)

When the credentials screen appears, the default username is Administrator and the password can be retreived by using the following command:

    aws ec2 get-password-data --instance-id <ID> --priv-launch-key <path/to/private_key>

Enter the credentials under 'More choices,' and voila!

![image](https://github.com/user-attachments/assets/62b78994-6cfa-4d19-82c3-98c0efc88d5e)

## References
Getting the password for the instance - [link](https://docs.aws.amazon.com/cli/latest/reference/ec2/get-password-data.html)

# Don't forget to terminate the instance!

![image](https://github.com/user-attachments/assets/e1b422c8-ac81-4c39-8ef6-04cae18a0b78)










