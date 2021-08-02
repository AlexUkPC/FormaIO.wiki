## Requirements: WSL2 with Ubuntu 20.04, Windows Terminal and Docker app

***

## 1. In Terminal  
>     git clone https://github.com/AlexUkPC/FormaIO --config core.autocrlf=input

>     cd FormaIO

>     cp -r env_example/ .env  

>     docker-compose run --rm web_formaio bin/rails webpacker:install   
> (when ask to override webpacker.yml answer n)  

>     cd ..  

>     cd FormaIO  

>     docker-compose up 
or 
>     docker-compose up -d
> (detached mode)  
## 2. Access it at in browser at localhost:3023 (Press on Migrate button if asked)  

***


## To use a custom local address:  
In file `Windows/system32/drivers/etc/hosts`(open it with Admin right access) add   
>     127.65.43.43 formaio.local  
Open cmd(Run as administrator) 
>     netsh interface portproxy add v4tov4 listenport=80 listenaddress=127.65.43.43 connectport=3023 connectaddress=127.0.0.1  
Restart the container in terminal with Ctrl+C(or `docker-compose stop` if it's started in detached mode) and 
>     docker-compose up -d