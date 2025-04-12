## Access

To begin, access the lab environment from the AWS Canvas page.

From this lab environment we are able to start the lab by pressing the button "Start Lab." After initialization, we can run the following command similar to 'whoami' in the console:

![image](https://github.com/user-attachments/assets/025d6cf7-a3a9-43a6-89db-b1413cb659c3)

This is our command line within our AWS lab environment, but there is also a graphical interface which is much easier to use. To get there, select 'AWS' from the top right.

![image](https://github.com/user-attachments/assets/78de8e57-01aa-41f3-84a2-3ca0c55a5625)

This will bring us to the following page where most of our work will be done:

<img src=https://github.com/user-attachments/assets/5da3e264-dbb9-4fda-b730-54c6a9b98501 width=800>

## The Basics

Launching an instance is very easy in AWS. Instances in AWS are under the _**EC2 service**_. To launch our first instance, follow these instructions:

1. Search EC2 at top
2. Go to EC2 Dashboard
3. Click on Instances from the side menu
4. Select the 'Launch Instances' button
5. Give it a name
6. Settings (all default): Amazon Linux, t2.micro free tier, Default key pair (vockey)
7. Create new Security group that allows Inbound SSH for anywhere
8. Select 'Launch Instance' when finished

> <img src=https://github.com/user-attachments/assets/248d0522-c081-4cb2-ad85-d578b9aad603 width=800>
>
> Example instance creation page

After the instance is created, we should be able to see it running! From the top-left hamburger menu, select **instances**.

![image](https://github.com/user-attachments/assets/3f8839d8-472f-46e3-98c1-ffbdfd4b23b2)

---

Now, if we want to access this novel instance, one option is through SSH. And, since we set up a key pair, we can use it to connect to our instance.

1. In the CLI environment, select `Details > Show > Download PEM`
2. From the GUI management console, navigate to the instances page, find the instance we created, and scroll to find its public IP
3. In a local command line, enter the following command to use the key to connect to the instance

```
ssh -i <path_to_key> ec2-user@<public_ip>
```

> ![image](https://github.com/user-attachments/assets/9de0ddc0-80f1-475b-b99f-da856060982f)
>
> End result of using SSH to connect to the instance we created



















