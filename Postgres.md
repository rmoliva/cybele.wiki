Para entrar en la consola de postgresql:

 `sudo -i -u postgres`

 `psql`

Se puede cambiar la contraseña de la cuenta postgres dentro de la consola:

`ALTER USER Postgres WITH PASSWORD '<newpassword>';`

Crear un nuevo role de postgresql (usuario), dentro de la consola:

`create role cybele with createdb login password 'cybele';`

Para instalar la gema: 

 `sudo apt-get install libpq-dev`

 `gem install pg`

Editar el fichero: 

`sudo mcedit /etc/postgresql/9.3/main/postgresql.conf`

Y descomentar:

`listen_addresses = 'localhost'`

Editar el fichero: 

`sudo mcedit /etc/postgresql/9.3/main/pg_hba.conf`


