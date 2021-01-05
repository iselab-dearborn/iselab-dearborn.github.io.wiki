## Install phpMyAdmin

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