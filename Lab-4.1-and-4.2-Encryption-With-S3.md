# Working with Server-Side Encryption

To start using Amazon's encryption services, we first need a storage service: S3. Navigate to S3 and create a bucket. Name it whatever you like, and maybe even upload something to it for testing purposes, as seen here:

> <img src=https://github.com/user-attachments/assets/08a4a7cf-fc9a-4232-8f47-ed778aa6335d width=700>
> 
> *Post-bucket creation*

Now, there are a few types of server-side encryption we can utilize: **Native S3 SSE** (just native server-side encryption), or **SSE-KMS** (SSE with key management service). When uploading an item to an S3 bucket, we can specify what kind of encryption to use under the *permissions* tab by selecting SSE or SSE-KMS. By selecting the former, the file will have the follow attribute:

> <img src=https://github.com/user-attachments/assets/695ec2e2-3a1d-4a00-ba1b-0e3ee4cf2587 width=400>
>
> _File encryption using SSE_

To use the Key Management Service, navigate to the Key Management Service in the search bar and create a new key pair. For this example, a symmetric key was used with "vocareum", "voclabs", and "vocareum-eventbridge" permissions for administration and usage.

> <img src=https://github.com/user-attachments/assets/c9466339-39ba-4002-992b-2749af9b375b width=800>
>
> _Key creation with KMS_

Now, when uploading a file, we have the ability to use the latter option and specify that the file should be encrypted using the key we just created:

> <img src=https://github.com/user-attachments/assets/0e37b63d-2c96-40d9-b3b4-ec665ac5c215 width=800>
>
> _File encryption with server-side key_

# Working With Client-Provided Keys

In addition to server-side encryption options, we can also use client-created keys to encrypt our files on the way in, instead of when they're already there. One option is using OpenSSL to create a key and use that for encryption. For example, this following command would create a secret key:

```
openssl.exe enc -aes-128-cbc -k secret -P

enc : which encryption algorithm to use to create the key
-k  : passphrase to use
-P  : print the key and exit
```

Now we can upload and download files to the S3 bucket from before. To upload with the key we created, we use the **`cp`** (Copy) command with **`s3`**:

```
aws s3 cp /path/to/file s3://bucket-name/additional/folders --sse-c -sse-c-key <ssl_key>
```

> <img src=https://github.com/user-attachments/assets/96c03770-6798-4197-b849-ae56d58314b1 width=800>
>
> _Uploading file to S3, encrypted_

After the upload complete, AWS will throw an error because it does not have control over the encryption of the uploaded file.

> <img src=https://github.com/user-attachments/assets/c072b876-de4a-49e6-bf89-3e832fc69356 width=800>
>
> _Client-encrypted file in S3_

We can also download this file, but we must use the same key so we can unencrypt the file.

```
aws s3 cp s3://bucket-name/same/file/path <destination> --sse-c --sse-c-key <same_key>
```

> <img src=https://github.com/user-attachments/assets/b4e81643-9e63-43fb-8980-b054c2711f45 width=800>
>
> _Downloading the same file and decrypting_


















