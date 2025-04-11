In order to create functional, sectioned-off networks, we need to first create a few things.

First, we need to have a VPC to work within. For this lab, we created a default VPC with a `/16` CIDR block.

> <img src=https://github.com/user-attachments/assets/45590824-8a5d-494b-ac71-bd187cde5b5e>
>
> _VPC creation_

Next, we need to create two different subnets. This will later confirm if we set up our connections correctly. The public subnet should automatically be assigned a public IP, but turn this setting off for the private subnet.

> <img src=https://github.com/user-attachments/assets/14cab5d3-7a99-4315-8e51-4b7b3cdf76a9>
>
> _Public subnet creation_

> <img src=https://github.com/user-attachments/assets/32b58451-c08e-4db8-aee7-0d018cdd1962>
>
> _Private subnet creation_

For the final step of set up, we need route tables to route traffic between subnets and the internet.

![image](https://github.com/user-attachments/assets/bfec8494-36d5-49c4-a2b5-19352a98907c)

![image](https://github.com/user-attachments/assets/b81e4eb8-537b-4e6a-a9f4-9a4c3aeac1ae)

![image](https://github.com/user-attachments/assets/aca7f9ba-0129-41e4-811e-b48657509ad6)

![image](https://github.com/user-attachments/assets/fcfc3afe-32b7-42c0-8cf5-752f54fc0f2b)

![image](https://github.com/user-attachments/assets/bdea4d64-b378-4fee-8f10-b81fab982151)

![image](https://github.com/user-attachments/assets/c96b5f9a-17c3-4fac-a9da-0600efa6e0da)



