## Prerequisites

 - You need to install [Docker](https://www.docker.com) in your localhost. The installation depends on which operating system you use. Then, [click here](https://docs.docker.com/get-docker/) to see how to install it on your machine.
 - All steps require the use of Console/Terminal.
 - Install MySQL. [Click here](https://github.com/iselab-dearborn/iselab-dearborn.github.io/wiki/Install-Docker-MySQL) to see how to install it on Docker Container

## Steps

1. Download Docker phpMyAdmin Image

```console
docker pull phpmyadmin/phpmyadmin:5.0.0
```

2. Start a new phpMyAdmin Container

```console
docker run -d --link mysql:db --name phpmyadmin -p 8081:80 phpmyadmin/phpmyadmin:5.0.0
```

When the process is over, you can access this tool at your browser by accessing:

```console
http://localhost:8081
```

## Screen shots

## More Information

Please see the full documentation at https://hub.docker.com/r/phpmyadmin/phpmyadmin/