# 1. In FormaIO folder:  
> > ## Open it with Visual Studio Code  
> > > 1. View->SCM or Ctrl+Shift+G G or Source Control in left side menu ==> make sure you are on "main" branch and click on Syncronize Changes
> > > 2. In left bottom corner make sure you are on "main" branch and click on Syncronize Changes


> ### or  
> > ## Open it with terminal    
> > > 1.     git checkout main
> > > 2.     git pull origin main
# 2. In case of added gems  
Error like this: Could not find <gem_name> in any of the sources (Bundler::GemNotFound)
> ## In terminal  
>     docker-compose run --rm web_formaio bundle  

>     docker-compose run --rm webpack_dev_server_formaio bundle
# 3. Restart server  
> ## In terminal  
> 1.     docker-compose stop    
> 2.     docker-compose up -d
# 4. In case of changes in DB  
> in browser press on Migrate button