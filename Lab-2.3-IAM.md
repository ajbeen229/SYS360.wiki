# IAM [Identity and Access Management]

> Managed Policies - Policies applied to multiple users or groups  
> Inline Policies - Policies applied to **one** user or group

The IAM service is used to assign roles and permissions to different users and groups within an organization or environment. This service's dashboard can be viewed by searching for 'IAM' in the AWS web console.

To manage users, select **Users** on the left side menu. To manage the roles and permissions, select **User groups**. This first thing to do in this lab is to add users to their respective groups. This can be done by selecting user groups, then selecting the group we want to add them to:

<img src=https://github.com/user-attachments/assets/8d56b9e8-862c-4e17-8e79-f3f7c4d8fbec width=900>

Do this for each user you wish to add to each group. If set up properly, each user should only have access to each resource that is specified in each group's permission list. For example, **user-1** (in this lab) does not have access to EC2 instances:

<img src=https://github.com/user-attachments/assets/f8b759a4-6622-4907-8ca0-d49b0eac6287 width=900>

However, they do have access to the S3 buckets that were defined in their group's permissions:

<img src=https://github.com/user-attachments/assets/1eac1d72-84ce-4adb-9ffe-022de1511600 width=750>

On the other hand, **user-2** does have access to the EC2 instances as seen here, because they were added to the correct group with permission to view (and only view) EC2 instances.

<img src=https://github.com/user-attachments/assets/37a0e18d-1b26-4d27-9dcc-ff636e6e7053 width=750>

Finally, the last user, **user-3**, had access to start and stop EC2 instances. This was fully implemented as seen here:

<img src=https://github.com/user-attachments/assets/9c00c6d9-5428-4f13-a274-c8042107cb87 width=750>























