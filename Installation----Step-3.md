Now is a good time to create Postgresql user **ngnms**
We use the same **ngnms** user to simplify installation in manual, but in theory any other user should work if proper settings are propagated to all configuration files.

Easiest option of all is do this: 

    $ createuser --interactive --pwprompt 
    Enter name of role to add: ngnms
    Enter password for new role: 
    Enter it again: 
    Shall the new role be a superuser? (y/n) n
    Shall the new role be allowed to create databases? (y/n) y
    Shall the new role be allowed to create more new roles? (y/n) n

It will create the user with password and rights to create DBs. If DB admin and ngnms roles are to be shared, add superuser role to the new user as well.

or alternatively you can do this from psql client as postgres superuser:

    $ psql
    CREATE USER ngnms CREATEDB;

Do not create a new database just yet. We provide a script, which will help you with this and related tasks.