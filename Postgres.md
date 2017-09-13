![postgresql](https://user-images.githubusercontent.com/18387694/30388629-a16c661a-9886-11e7-9e82-3f6a22d10272.jpg)

# Instalação 
## Postgres 
```
$ sudo apt-get update
$ sudo apt-get install postgresql postgresql-contrib
```

## pgAdmin 4 

### Install dependencies, create a virtual environment, download, install & configure

sudo apt-get install virtualenv python-pip libpq-dev python-dev

```
virtualenv pgadmin4
cd pgadmin4
source bin/activate
```

```
pip install https://ftp.postgresql.org/pub/pgadmin/pgadmin4/v1.6/pip/pgadmin4-1.6-py2.py3-none-any.whl
```

### Configure


Write the SERVER_MODE = False in lib/python2.7/site-packages/pgadmin4/config_local.py to configure to run in single-user mode:
```
echo "SERVER_MODE = False" >> lib/python2.7/site-packages/pgadmin4/config_local.py
```
### Run
```
python lib/python2.7/site-packages/pgadmin4/pgAdmin4.py
```
### Access
```
http://localhost:5050
```


# Manage
## Switching Over to the postgres Account

The installation procedure created a user account called postgres that is associated with the default Postgres role. In order to use Postgres, we can log into that account.

Switch over to the postgres account on your server by typing:

```
$ sudo -i -u postgres
```

You can now access a Postgres prompt immediately by typing:

```
$ psql
```

You will be logged in and able to interact with the database management system right away.

Exit out of the PostgreSQL prompt by typing:

```
postgres=# \q

```

## Backup and Restore

### Backup
```
pg_dump -U username -f backup.sql database_name
```

### Restore
```
psql -d database_name -f backup.sql
```
