Welcome to the teste wiki!<br>
# Comandos postgresql usando o nosql.<br>

*  ####  `Sudo su – postgres`    //  _**Para  entrar no postgres.**_

*  ####  `createdb nomedobanco`  //  _**Criar um banco de dados.**_

*  #### `psql nomedobanco`    //  _**Entrar no banco de dados.**_ 

*  #### `create table usuarios ( usuario JSONB );` //  _**Criar um banco nosql (jsonb).**_

*  #### `INSERT INTO usuarios (usuario) values (‘{“nome”vagner”,”idade”:34:”}’);`   //   _**Para inserir dados.**_

*  #### `UPDATE usuario SET usuarios = '{"nome":"Vaggner"}' WHERE usuarios ->> 'nome' = 'Vagner'`   //   _**Para atualizar os dados.**_

* #### `DELETE FROM usuario WHERE (usuarios ->> 'nome') = 'José'` // _**Para deletar um dado.**_

*  #### `SELECT * FROM usuario WHERE usuarios ->> 'nome' = 'Vagner' ` //   _**Pesquisar por um dado especifico.**_

*  #### `SELECT * FROM USURAIO`   //  <em> Para mostrar todos dados.</em>
<br>


#### (Site referencia. [Postgres Json](http://www.postgresqltutorial.com/postgresql-json/)).
<br>

# Para instalar o PostgreSQL:

`* deb http://apt.postgresql.org/pub/repos/apt/ xenial-pgdg main `

`* wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | \`
`*   sudo apt-key add -`
`* sudo apt-get update`

`* apt-get install postgresql-9.6`
 <br>
Isso segundo o site, mas no meu note deu erro na instalação por isso baixei pelo _**Gerenciador de Aplicativos**_.
(Link do site para instalação : [PostgreSQL](https://www.postgresql.org/download/linux/ubuntu/))

Caso de algum erro com a senha do **postgreSql** tem que mexer no _pg_hba.conf_.
* Abra o pg_hba.conf no editor ou pelo terminal. 
* E edite a linha `host all all 127.0.0.1/32 md5` para `host all all 127.0.0.1/32 trust`.
* Com isso todos usuários ficarão sem senha para logar, mas só precisa fazer isso caso não configure a senha ao instalar o PostgreSql, que foi meu caso.


To usando  o pgAdmin, fica mais fácil que usar o terminal. [pgAdmin](https://www.pgadmin.org/)
