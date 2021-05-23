# Docker Private Registry

As learned previously, Docker Registry is a storage and distribution system for named Docker images and there are two types of registries i.e. Public and Private. We have already learned about the Public registry in our previous lab. Now let's understand what is the Private registry.

A Private Docker Registry allows you to share your custom base images within your organization, keeping a consistent private, and centralized source of truth for building blocs of your architecture. A private docker registry gives you a better performance for big clusters and high-frequency roll-outs plus added features like access authentication.

## How to set up a Private Registry

When we set up a private registry, we assign a server to communicate it with Docker Hub over the Internet. The role of the server is to pull and push images, store them locally, and share them among other Docker Hosts.

### Step 1: Create Registries Directory
Create a new directory that will store all the required configuration files
```
mkdir -p registry/{nginx,auth}
cd registry/
mkdir -p nginx/{conf.d/,ssl}
```

### Step 2: Create docker-compose script and define services
You need to create a docker-compose.yaml script. This defines the services you want to setup a private registry.
```
nano docker-compose.yaml
```
Copy the below contents to the docker-compose file
```
version: '3'
services:
#Registry
  registry:
    image: registry:2
    restart: always
    ports:
    - "5000:5000"
    environment:
      REGISTRY_AUTH: htpasswd
      REGISTRY_AUTH_HTPASSWD_REALM: Registry-Realm
      REGISTRY_AUTH_HTPASSWD_PATH: /auth/registry.passwd
      REGISTRY_STORAGE_FILESYSTEM_ROOTDIRECTORY: /data
    volumes:
      - registrydata:/data
      - ./auth:/auth
    networks:
      - mynet
#Nginx Service
  nginx:
    image: nginx:alpine
    container_name: nginx
    restart: unless-stopped
    tty: true
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/conf.d/:/etc/nginx/conf.d/
      - ./nginx/ssl/:/etc/nginx/ssl/
    networks:
      - mynet
#Docker Networks
networks:
  mynet:
    driver: bridge
#Volumes
volumes:
  registrydata:
    driver: local
```
Save and close the file.

### Step 3: Move to nginx/conf.d
```
cd nginx/conf.d/
```
Create a virtual host file name `registry.conf`
```
nano registry.conf
```
Add the following contents to the file:
```
upstream docker-registry {
    server registry:5000;
}

server {
    listen 80;
    server_name registry.example-server.com;
    return 301 https://registry.example-server.com$request_uri;
}

server {
    listen 443 ssl http2;
    server_name registry.example-server.com;

    ssl_certificate /etc/nginx/ssl/fullchain.pem;
    ssl_certificate_key /etc/nginx/ssl/privkey.pem;

    # Log files for Debug
    error_log  /var/log/nginx/error.log;
    access_log /var/log/nginx/access.log;

    location / {
        # Do not allow connections from docker 1.5 and earlier
        # docker pre-1.6.0 did not properly set the user agent on ping, catch "Go *" user agents
        if ($http_user_agent ~ "^(docker/1.(3|4|5(?!.[0-9]-dev))|Go ).*$" )  {
            return 404;
        }

        proxy_pass                          http://docker-registry;
        proxy_set_header  Host              $http_host;
        proxy_set_header  X-Real-IP         $remote_addr;
        proxy_set_header  X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header  X-Forwarded-Proto $scheme;
        proxy_read_timeout                  900;
    }

}
```
### Step 4: Configure SSL Certificate and Basic Authentication
```
cd registry/nginx/ssl
$ openssl genrsa -out devdockerCA.key 2048
$ openssl reg -x509 -new -nodes -key devdockerCA.key-days 10000 -out devdockerCA.crt
$ openssl genrsa -out domain.key 2048
$ openssl reg -new key domain.key -out dev-docker-registry.com.csr
$ openssl x509 -req -in dev-docker-registry.com.csr -CA devdockerCA.crt -CAkey devdockerCA.key -CAcreateserial -out domain.crt -days 10000
$ sudo mkdir /usr/local/share/ca-certificates/docker-dev-cert
$ sudo cp devdockerCA.crt /usr/local/share/ca-certificates/docker-dev-cert
$ sudo update-ca-certificates
$ sudo service docker restart
$ cd ~/docker-registry/nginx
$ openssl genrsa -out devdockerCA.key 2048
$ openssl reg -x509 -new -nodes -key devdockerCA.key-days 10000 -out devdockerCA.crt
$ openssl genrsa -out domain.key 2048
$ openssl reg -new key domain.key -out dev-docker-registry.com.csr
$ openssl x509 -req -in dev-docker-registry.com.csr -CA devdockerCA.crt -CAkey devdockerCA.key -CAcreateserial -out domain.crt -days 10000
$ sudo mkdir /usr/local/share/ca-certificates/docker-dev-cert
$ sudo cp devdockerCA.crt /usr/local/share/ca-certificates/docker-dev-cert
$ sudo update-ca-certificates
$ sudo service docker restart
```
### Step 5: Run Docker Registry
```
docker-compose up -d
```
Check if the Registry and Nginx services are running:
```
docker-compose ps
```

### Step 6: Pull image from Docker Hub to a private registry
```
docker pull <image-name>
```
Add a tag to the image to label it for the private registry
```
docker image tag <image-name> myregistry.com/<new-image-name>
```
We can check the image that it is locally available
```
docker images
```

## Push Docker Image to a Private Registry
You need to login to Docker Hub 
```
docker login https://myregistry.com
```
Type in your username and password

Now you can push your image to the private registry using the following command:
```
docker push myregistry.com/<new-image-name>
```

See a list of images stored in the private Docker Registry:
```
HTTP -a example https://myregistry.com
```

You have successfully set up a private Docker registry.