# Docker Compose

Compose is a tool for defining and running multi-container Docker applications. With compose, you use a YAML file to configure your application's services. Then, with a single command, you can create, start and stop all the services from your configuration. 

## Let's Begin

First of all, to begin we need to create a ```docker-compose.yaml``` file which can include two or more applications. For us, we can take any two applications like Nginx for webserver and SQL for database just to start with.
The docker-compose file will look something like this:
```bash
---
version: '2'
services:
    databases:
        image: "opstree/empms-attendance:1.0"
        ports:
            - "3306:3306"
        environment:
            - MYSQL_ROOT_PASSWORD=password
            - MYSQL_DATABASE=mydb
            - MYSQL_USER=root 
            - MYSQL_PASSWORD=password
        volumes:
            - nginx_data:/var/lib/mysql
    
    webserver:
        image: "opstree/empms-webserver:1.0"
        ports: 
            - "8000:80"
        volumes:
            - nginx_data
        environment:
            - WEB_DATABASE_HOST=mydb:3306
            - WEB_DATABASE_PASSWORD=password
        depends_on:
            - databases

volumes:
    nginx_data: {}
```

Now, to run the docker-compose file we run the command ```docker-compose up``` and the applications will be up and running.
![](https://github.com/tanya-sapra/Demo-Lab/blob/main/compose/1.png)

If we want to check the docker containers running we use the command ```docker-compose ps```
![](https://github.com/tanya-sapra/Demo-Lab/blob/main/compose/2.png)

When we want to stop the applications and bring down our service we run the command ```docker-compose down``` 
![](https://github.com/tanya-sapra/Demo-Lab/blob/main/compose/3.png)
 