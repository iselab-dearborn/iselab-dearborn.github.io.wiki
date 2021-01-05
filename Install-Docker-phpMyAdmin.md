## Prerequisites

 - You need to install [Docker](https://www.docker.com) in your localhost. The installation depends on which operating system you use. Then, [click here](https://docs.docker.com/get-docker/) to see how to install it on your machine.
 - All steps require the use of Console/Terminal.
 - Install MySQL. [Click here](https://github.com/iselab-dearborn/iselab-dearborn.github.io/wiki/Install-Docker-MySQL) to see how to install it on Docker Container

## Steps

1. Download Docker phpMyAdmin Image

```properties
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

## Screenshots

**Login Page**

![Screen Shot 2021-01-05 at 1 57 05 PM](https://user-images.githubusercontent.com/114015/103687225-ed7ee000-4f5d-11eb-82c0-34764af373c9.png)

**Home Page**

![Screen Shot 2021-01-05 at 1 56 46 PM](https://user-images.githubusercontent.com/114015/103687228-eeb00d00-4f5d-11eb-9598-6f28627d9e0a.png)

## More Information

Please see the full documentation at https://hub.docker.com/r/phpmyadmin/phpmyadmin/