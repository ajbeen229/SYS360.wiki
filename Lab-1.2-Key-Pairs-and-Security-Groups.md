## Key Pairs

When using EC2 instances, there are no passwords to log in with. Instead, AWS utilizes key pairs for security. To generate a key pair, head to the EC2 dashboard and select key pairs on the left side.

<img src=https://github.com/user-attachments/assets/3ac7779b-154f-4489-bf2e-482730c28760 width=900>

From the page that appears, select 'Create key pair.' Here there are a few key options to pay attention to:

* **RSA** can be used with any instance that is create but **ED25519** can only be used with Linux and Mac
* **PEM** format is used for _OpenSSH_ while **PPK** is used with _PuTTY_. Choose wisely.

> If you use SSH with a Linux or Mac client, make sure to set correct permissions for the private key so only you can read it:
>
> **`chmod 400 key.pem`**

When these steps are completed, a new key pair will have been created.

![image](https://github.com/user-attachments/assets/aa8452f0-5dc0-4aad-858e-0fbb6307743c)





















