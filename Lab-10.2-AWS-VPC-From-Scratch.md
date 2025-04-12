In order to create functional, sectioned-off networks, we need to first create a few things.

First, we need to have a VPC to work within. For this lab, we created a default VPC with a `/16` CIDR block. We also need an **`internet gateway`**.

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

1. Create route tables for both the public and private VPCs
2. Associate each route table with its respective subnet [`Route Table ID > Subnet Associations > Edit Subnet Associations`]
3. For the **Public** subnet, add a route to the internet gateway we created earlier {`0.0.0.0/0 address`, `Internet Gateway target`}

> <img src=https://github.com/user-attachments/assets/bfec8494-36d5-49c4-a2b5-19352a98907c>
>
> _Public route table finalized_

> <img src=https://github.com/user-attachments/assets/b81e4eb8-537b-4e6a-a9f4-9a4c3aeac1ae>
>
> _Private route table finalized_

Now, to test the connections within the VPC we created, we need a couple EC2 instances. Create two instances, and ensure they are using the VPC's respective subnets by editing the network connections section. One instance should be using the public subnet, and the other the private subnet. Finally, allow inbound ICMP connections for both security groups.

> For the following screenshots, the public subnet is using the `10.0.1.0/24` address space and the private subnet is using the 10.0.2.0/24 address space.

As shown in the following screenshots, the private subnet is able to ping the public subnet but not reach the internet. This is working as intended.

> <img src=https://github.com/user-attachments/assets/aca7f9ba-0129-41e4-811e-b48657509ad6 width=500>
>
> _Ping from private > public (successful)_ 

> <img src=https://github.com/user-attachments/assets/fcfc3afe-32b7-42c0-8cf5-752f54fc0f2b width=500>
>
> _Ping from private > internet (unsuccessful)_

Additionally, the public subnet is able to ping the private subnet **and** the internet, letting us know our route tables were set up correctly.

> <img src=https://github.com/user-attachments/assets/bdea4d64-b378-4fee-8f10-b81fab982151 width=500>
>
> _Ping from public > private (successful)_

> <img src=https://github.com/user-attachments/assets/c96b5f9a-17c3-4fac-a9da-0600efa6e0da width=500>
>
> _Ping from public > internet (successful)_



