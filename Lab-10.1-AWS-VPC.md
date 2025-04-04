## Intro
> VPCs, or Virtual Private Clouds, are a way to segment resources within the AWS cloud landscape. Just as one can create network segments with physical hardware, AWS can replicate the intended purposes with cloud-based networking.

## Create a New Non-Default VPC

For this lab, we are creating a VPC with one public subnet. Navigate to the VPC console and select **Create VPC**. From here, we need to select **VPC and more** to give us more configuration options. Make sure to give it a name, and configure the following options:
* CIDR/24
* 1 availability zone
* 1 public subnet
* 0 private subnets

Select **Create VPC**.

> <img src=https://github.com/user-attachments/assets/8dbc8d14-0c81-475e-98e7-0663bfbb2e90 width=400>
>
> _Creating a new VPC_

## Viewing VPC information

After creating the VPC, we can view its various configurations.

### `VPC/Subnets`

> <img src=https://github.com/user-attachments/assets/9ed2b18a-eacb-4002-a373-ceb4c32873f8>
>
> _Public subnet we created_

### `VPC/Internet gateways`

> <img src=https://github.com/user-attachments/assets/508477c8-7751-4edc-83b6-53411e062412>
>
> _Internet gateway that was created automatically to ensure outside access from within_

### `VPC/Route tables`

> <img src=https://github.com/user-attachments/assets/69eafb4a-6440-4971-9267-150d2cc201f8>
>
> _Custom routing table that was created automatically (more on this later)_

## Launching an instance with VPC 

When launching an instance, typically a VPC is chosen for you. Now that we have created our own, we can use it to place instances in their own subnets.

Create a new instance and under network settings, select the VPC that we created.

> <img src=https://github.com/user-attachments/assets/95a042c9-415c-4325-8ccd-1d1f5dee14c8>
>
> _Selecting a VPC_

After assigning the instance a VPC subnet, we can see that it gained a private IP address. Non-default VPCs do not automatically get assigned a public IP address.

> <img src=https://github.com/user-attachments/assets/89e00e6b-6e5a-4dd1-a809-eb0bd75fa94f>
>
> _Instance created with VPC subnet_

## Elastic IPs

To correct for this, we can assign the instance an _elastic IP_. This is a static IP address that can be allocated and reassigned as needed throughout the environment. With Amazon's free plan, only 5 elastic IPs can be created at once.

Remaining within the VPC console, select **Elastic IPs**. Allocate a new Elastic IP, select it after creation, select **Actions**, then finally **Associate Elastic IP Address**. Associate this public IP address with the instance we created.

> <img src=https://github.com/user-attachments/assets/9556d052-4663-4ef3-a440-31cead2a54a8>
>
> _Assigning Elastic IP_

## Example Usage With Web Server

After creating the instance and assigning it an Elastic IP, quickly spin up a web server on said instance. This lab used Apache. Since we associated the Elastic IP with this instance, we can access it from the web browser, as seen below. We can also use a DNS service such as DuckDNS to assign a subdomain to this Elastic IP.

> <img src=https://github.com/user-attachments/assets/3dd16361-cba8-4ae0-981b-bf9344c33a37>
>
> _Accessing web server via Elastic IP_

> <img src=https://github.com/user-attachments/assets/998c8e91-93a2-4a69-9804-4e438cc9e86e>
>
> _Accessing web server using subdomain from DuckDNS_
