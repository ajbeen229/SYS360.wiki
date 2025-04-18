## Using a NAT Gateway

If we want to give the private subnet form the previous lab internet access, one way of doing so is with the NAT gateway. A NAT gateway allows a private subnet to access the internet without exposing it to the internet.

To start, create a NAT gateway in hte VPC console. Make sure to put it on the **public subnet** and give a **public IP address**. Next, add a new route for the private subnet to use this gateway. the destination for now can be `0.0.0.0/0` and the service should be **NAT gateway**.

> <img src=https://github.com/user-attachments/assets/72eb826d-6084-4f38-9c55-5e0364ee90c9>
>
> _Adding the NAT gateway to the private subnet's routes_

Now, if we access the instance inside our private subnet, it should be able to reach the internet, as seen below. In this example we are able to ping `8.8.8.8` as well as access a public repository for applications such as netcat.

> <img src=https://github.com/user-attachments/assets/1fc48f80-95a8-48d2-902f-eb2ecf385436>
>
> _Accessing the internet from private subnet_

## Using NACLs

> Instead of using security groups, we can use NACLs (Network Access Lists). These are like security groups but they apply to the entire subnet, not just an instance. 

### Setup

We created another Linux instance to act as our jump box on the public subnet, and set up a simple web server on the current instance, listening on ports 80 and 8080. Next, we updated the security groups for each instance (public-web, public-jump, private) to testing purposes:

* Public-Web instance should allow port 80 and 8080 inbound and all outbound
* Public-Jump should allow SSH inbound from All and all outbound
* Private should allow SSH Inbound from all and all traffic outbound

### Before NACLs

After the above rules were implemented, we can see from the below screenshots that we have access to the necessary components.

> <img src=https://github.com/user-attachments/assets/bee0c217-bb09-4b81-a658-974cff52b982>
>
> _Workstation access to webpage on port 80_

> <img src=https://github.com/user-attachments/assets/c91d647b-bf14-4423-8c25-f35a413eb5a2>
>
> _Workstation access to webpage on port 8080_

> <img src=https://github.com/user-attachments/assets/0ca1719a-4e0b-4e9f-98e0-57b62f4d1044>
>
> _cURL access to webpage on ports 80 and 8080_

> <img src=https://github.com/user-attachments/assets/4e85c35a-198f-43a7-92c4-e8f1bfd56f8c>
>
> _FTP access to internet_

### After ACLs

Then, we created two ACLs, public and private. Then, we were tasked with creating the following rules:

| Public ACL                                                                    | Private ACL                                                                |
|-------------------------------------------------------------------------------|----------------------------------------------------------------------------|
| Allow Internet access to port 80 on your Public Instance (web server)         | Allow inbound SSH to your Private Instance from your Bastion-Jump Box Only |
| Allow Private Subnet access to port 8080 on your Public Instance (web server) | Allow all other inbound access                                             |
| Block Internet access to port 8080 on your Public Instance (web server)       | Block outbound access to FTP (port 21) from Private subnet                 |
| Allow all other inbound access                                                | Allow all other outbound access from the Private subnet                    |
| Allow outbound Internet access                                                |                                                                            |

Now, we should have more restricted access, as seen below.

> <img src=https://github.com/user-attachments/assets/0dc639b8-bc15-4514-8f4f-9b251793844e>
>
> _Blocked access to webpage on port 8080_

> <img src=https://github.com/user-attachments/assets/6a8ca2b7-e961-463d-be1d-7e99b07238e4>
>
> _Allowed cURL access internally to 8080_

> <img src=https://github.com/user-attachments/assets/458dc535-08ff-4a06-9ef4-f0e3db767538>
>
> _Blocked FTP access_

### ACL Rules

Below are screenshots showing what these rules would look like to allow and restrict access for the goals outlined in the table above.

> <img src=https://github.com/user-attachments/assets/b10121b2-e88a-483d-bb77-8147f1772c1a>
>
> _Public NACL inbound rules_

> <img src=https://github.com/user-attachments/assets/18a796bd-34bf-4d63-953a-03fb759eab21>
>
> _Public NACL outbound rules_

> <img src=https://github.com/user-attachments/assets/8f92ad51-4b61-4c30-854b-6c0181420ef1>
>
> _Private NACL inbound rules_

> <img src=https://github.com/user-attachments/assets/635f5e08-c3fb-4e46-be87-21426fb8c92d>
>
> _Private NACL outbound rules_






















