# Working With EBS

EBS stands for Elastic Block Storage and serves as storage for compute services in AWS. Creating a volume is very easy, just head to EC2, select volumes, and create a new volume from the button. Additionally, we can add tags to the volume to specify things like a name. **Take note of the volume label as we will need it later to mount the volume to the file system**.

> <img src=https://github.com/user-attachments/assets/38a07d31-afb1-4e48-a1dd-7d75ecc1739d width=900>
>
> _Creating a volume_

Furthemore, we can attach this volume to an instance in order to make use of its storage capacity. To do this, select the volume, select actions, then attach volume. As shown in the screenshot below, the volume now says 'in use' as compared to the previous screenshot.

> <img src=https://github.com/user-attachments/assets/50a10e84-bccb-4e45-9332-6bd36f0ff903>
>
> _Attaching the volume_

Now, to use the volume, we have to create a file system for it and mount it. This is relatively easy for both Windows and Linux, but this lab used Linux. Here are the commands to mount the new volume:

```
sudo mkfs -t ext3 /dev/<label>
sudo mkdir /mnt/<mount-point>
sudo mount /dev/<label> /mnt/<mount-point>
```

In order to have the volume mounted to the volume each time the instance runs, use this command:

    echo "/dev/sdf   /mnt/data-store ext3 defaults,noatime 1 2" | sudo tee -a /etc/fstab

We can then begin to add files to our new volume!

> <img src=https://github.com/user-attachments/assets/e13faf5a-2355-4f86-bcd7-45c5425db8d7>
>
> _Adding a file to the new volume_

Now, it's always a good idea to have backups of files, and in some cases an entire volume. With EBS, we can do exactly that. To create a snapshot of a volume, select the volume, then actions, then create snapshot. We can once again apply tags such as a name or anything we want.

> <img src=https://github.com/user-attachments/assets/55b16465-6505-4595-9270-a714d519b9a5 width=900>
>
> _Creating a volume snapshot_

If a file or multiple files were to go missing or were deleted from our original volume, we have a backup in the form of a snapshot that we can use to create a new volume from. In the snapshots menu, select the snapshot with a deleted file, then actions, then create volume from snapshot. Using the same attach and mount process from before, we can fully retore the missing contents.

> <img src=https://github.com/user-attachments/assets/15c2968a-7cf1-42c7-9a61-e37c17e8400c>
>
> _Restoring deleted contents_














