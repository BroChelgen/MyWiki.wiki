# Database
## re-build data base
re-build data base, schema, and load fixtures  
`clear`  
`php bin/console doctrine:database:drop --force`  
`php bin/console doctrine:database:create`  
`php bin/console doctrine:schema:update --force`  
`php bin/console doctrine:fixtures:load --group=main -n`  

# server symfony
## start server 
`php bin/console symfony server:start --no-tls`
## stopserver 
`php bin/console symfony server:stop`

# test