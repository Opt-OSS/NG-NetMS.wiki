# Install and configure your DB server or cluster of DB servers.

## Ubuntu
Quickest way to get PGSQL is to use apt-get utility.

`sudo apt-get update`

`sudo apt-get install postgresql postgresql-contrib`

In order to install and configure a cluster of PGSQL servers, follow the original documentation on http://postgresql.org

To start, stop or restart PGSQL use the /etc/init.d/postgresql script:

`# /etc/init.d/postgresql start`

`user@snf-30974:/etc/init.d$ sudo ./postgresql start`

Verify PGSQL operation with:

`postgresql status`

## Centos

Which version of PGSQL you get by default will depend on the version of the distribution.
You may use PostgreSQL Yum Repository, if the version supplied by your operating system is not the one you want.
The PostgreSQL Yum repository currently supports many Linux and Unix distributions.

In order to use the PostgreSQL Yum Repository repository, you must first install the repository RPM. 
For example download the 9.5 RPM from the repository RPM listing, and install it with commands:

`yum install http://yum.postgresql.org/9.5/redhat/rhel-7-x86_64/pgdg-redhat95-9.5-2.noarch.rpm`
`sudo /usr/pgsql-9.5/bin/postgresql95-setup initdb`

Enable PostgerSQL 9.5 and start:

`sudo systemctl list-unit-files | grep postgresql`

`sudo systemctl enable postgresql-9.5.service`

`sudo systemctl start postgresql-9.5.service`

Check your work:

`service postgresql-9.5 status`

`psql --version`




