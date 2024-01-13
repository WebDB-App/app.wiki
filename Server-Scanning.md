## Server Discovery

WebDB scan common range of port used by database (eg, 3307 for MySQL)
By default, only `localhost` is scanned but you can add as many as you want with the env var `ADD_HOSTS` :

Here is the docker-compose used for demo server
```
    demo-app:
        image: webdb/app
        restart: always
        networks:
            - landing
        environment:
            ADD_HOSTS: demo-maria,demo-postgre,demo-mongo
``` 


## Guess Password

Try common user/password combination 
If you enter a user or password input, it will guess based on

#### Caution : trigger many parallel connection