> ## in .env/development/web_formaio add
>     ADMIN_EMAIL=<change this to desired email address>
>     ADMIN_USERNAME=<change this to desired username>
>     ADMIN_PASSWORD=<change this to desired password>
> ## In terminal 
>     docker-compose exec --user "$(id -u):$(id -g)" web_formaio bin/rails db:seed