## Prerequisites

 - You need to install [Docker](https://www.docker.com) in your localhost. The installation depends on which operating system you use. Then, [click here](https://docs.docker.com/get-docker/) to see how to install it on your machine.
 - All steps require the use of Console/Terminal.

## Steps 

1. Download Docker MySQL Image

```console
docker pull mysql:5.7
```

2. Start a new MySQL Container

```console
docker run -d -p 3306:3306 --name mysql -e MYSQL_ROOT_PASSWORD=root mysql:5.7
```

Note that most important option is the `MYSQL_ROOT_PASSWORD`, We also use the `-d` option to run the container as a background process

When the process is over, you can use the following information to access this database:

| Properties  |          Value           |
| ----------- | :----------------------: |
| HOST        | localhost (or 127.0.0.1) |
| PORT        |           3306           |
| DB_USER     |           root           |
| DB_PASSWORD |           root           |

## MySQL Clients

MySQL provides several clients to access the databases and perform commands/scripts such as [MySQL Workbench](https://dev.mysql.com/downloads/workbench/) and [phpMyAdmin](http://phpmyadmin.net). 

- [Click here](https://github.com/iselab-dearborn/iselab-dearborn.github.io/wiki/Install-Docker-phpMyAdmin) to install a container for phpMyAdmin

## Screen shots

If everything is running properly, you will be able to see the following screen shots:

**Image**

![Screen Shot 2021-01-05 at 1 49 55 PM](https://user-images.githubusercontent.com/114015/103686527-f4f1b980-4f5c-11eb-8ad6-acd19d3c2bfd.png)

**Container**

![Screen Shot 2021-01-05 at 1 49 13 PM](https://user-images.githubusercontent.com/114015/103686600-105cc480-4f5d-11eb-9fdd-4af665feeb28.png)

## More Information

Please see the full documentation at https://hub.docker.com/_/mysql
