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















