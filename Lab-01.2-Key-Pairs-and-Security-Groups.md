## Key Pairs

When using EC2 instances, there are no passwords to log in with. Instead, AWS utilizes key pairs for security. To generate a key pair, head to the EC2 dashboard and select key pairs on the left side.

<img src=https://github.com/user-attachments/assets/3ac7779b-154f-4489-bf2e-482730c28760 width=900>

From the page that appears, select 'Create key pair.' Here there are a few key options to pay attention to:

* **RSA** can be used with any instance that is created, but **ED25519** can only be used with Linux and Mac
* **PEM** format is used for _OpenSSH_ while **PPK** is used with _PuTTY_. Choose wisely.

> If you use SSH with a Linux or Mac client, make sure to set correct permissions for the private key so only you can read it:
>
> **`chmod 400 key.pem`**

When these steps are completed, a new key pair will have been created.

![image](https://github.com/user-attachments/assets/aa8452f0-5dc0-4aad-858e-0fbb6307743c)

## Security Groups

Similarly to creating a key pair, we must now select Security Groups from the left side menu.

<img src=https://github.com/user-attachments/assets/d5f2cfae-1850-49ab-987c-c4a42a907e10 width=700>

Now we can create a basic security group with the least privelege. To do so, select 'Create security group.' From this new menu, there are some more details that we should pay attention to and configure:

* The name and description of a security group is very important and should always be as descriptive as possible while maintaining a minimal number of characters.
* We mainly want to add SSH access to this security group, but HTTP/S is good too. Click 'Add rule' for each new **inbound** rule:  

  ```
  HTTP  - Source [anywhere]  
  HTTPS - Source [anywhere]  
  SSH   - Source [my IP]  
  ```

  <img src=https://github.com/user-attachments/assets/88878286-6a3c-4549-b3bf-187af3e90ff6 height=600>

If these steps are followed, a summary should appear similar to this screenshot:

<img src=https://github.com/user-attachments/assets/6c839c83-7e47-42a0-af2b-00ae0c48dbcb width=900>



















