# 1. Change env variables
> ## in .env/development/web_formaio change following rows
>     ADMIN_EMAIL=<change this to desired email address>
>     ADMIN_USERNAME=<change this to desired username>
>     ADMIN_PASSWORD=<change this to desired password>
# 2. Restart server  
> ## In terminal  
> 1.     docker-compose stop    
> 2.     docker-compose up -d
# 3. Create admin user
> ## In terminal 
>     docker-compose exec --user "$(id -u):$(id -g)" web_formaio bin/rails db:seed