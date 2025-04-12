# Initial LAMP Setup and Testing

> In order to follow this guide, Amazon Linux 2 should be used.

To begin, create a new Linux instance and connect via SSH. Refer to previous pages if necessary. Then, we'll update the package manager and install **`Apache Web Server`**, **`MariaDB`**, and **`PHP`**. The first commands update packages to ensure everything can be installed properly and as up-to-date as possible.

```
sudo yum update -y
sudo amazon-linux-extras install -y lamp-mariadb10.2-php7.2 php7.2
```

This next set of commands will install and start the services.

```
sudo yum install -y httpd mariadb-server
sudo systemctl start httpd
sudo systemctl enable httpd
```

In order to test if our web service has been successfully installed and implemented, we can use the public DNS name of our instance in a browser, as seen below. The official Apache test page should appear.

> <img src=https://github.com/user-attachments/assets/1c8ed33e-76b2-4ae9-8528-36652d144dbe width=700>
>
> _Apache test page_

Now, we should set the proper permissions in order for the default user to manipulate files within the web server root directory. First, add the user to the Apache group. this group will be used to give access to the directories and files.

```
sudo usermod -aG apahche ec2-user
```

Log out and log back in to refresh groups. Now we set the permissions of the files and directories for the root directory and any (future) subdirectories.

```
sudo chown -R ec2-user:apache /var/www
sudo chmod 2775 /var/www && find /var/www -type d -exec sudo chmod 2775 {} \;
    This command changes permissions and then changes permissions on all existing directories
find /var/www -type f -exec sudo chmod 0664 {} \;
    Changes permissions on all existing files
```

Now we can test our server by adding a simple PHP file;

```
echo "<?php phpinfo() ?>" > /var/www/html/phpinfo.php
```

Navigate to the page we just created to verify that it was created:

> <img src=https://github.com/user-attachments/assets/00e58383-a690-4d74-aced-79a1ac22be69 width=700>
>
> _phpinfo page_

# Further Implementation

Start the mariadb server and run the following command to secure the database. Set a strong root password and reply yes to each prompt.

```
sudo mysql_secure_installation
```

> <img src=https://github.com/user-attachments/assets/f3bb9ff0-14c2-4929-918d-6a755f660e41 width=700>
>
> _MariaDB service running_

Now we can install phpMyAdmin. This will allow use to manage the database in a more cohesive way. Run the following commands to install:

```
sudo yum install php-mbstring -y
sudo systemctl restart httpd
sudo systemctl restart php-fpm
```

Download a source package for the latest phpMyAdmin with **`wget`**.

```
wget https://www.phpmyadmin.net/downloads/phpMyAdmin-latest-all-languages.tar.gz
mkdir phpmyAdmin
tar -xvzf <packageName> -C phpMyAdmin --strip-components 1
```

Now, if everything was installed properly, we should be able to navigate to our PHP web service.
> <img src=https://github.com/user-attachments/assets/4365e340-e3e0-4eaf-8a77-1ff4579877b6>
>
> _phpMyAdmin home page_


















