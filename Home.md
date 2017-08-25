Welcome to the teste wiki!<br>
# Comandos postgresql usando o nosql.<br>

* ####  `Sudo su – postgres`    //  _**Para  entrar no postgres.**_

* ####  `createdb nomedobanco`  //  _**Criar um banco de dados.**_

* #### `psql nomedobanco`    //  _**Entrar no banco de dados.**_ 

* #### `create table usuarios ( usuario JSONB );` //  _**Criar um banco nosql (jsonb).**_

* #### `INSERT INTO usuarios (usuario) values (‘{“nome”vagner”,”idade”:34:”}’);`   //   _**Para inserir dados.**_

* #### `UPDATE usuario SET usuarios = '{"nome":"Vaggner"}' WHERE usuarios ->> 'nome' = 'Vagner'`   //   _**Para atualizar os dados.**_

* #### `SELECT * FROM usuario WHERE usuarios ->> 'nome' = 'Vagner' ` //   _**Pesquisar por um dado especifico.**_

* #### `SELECT * FROM USURAIO`   //  <em> Para mostrar todos dados.</em>
<br>


# (Site referencia. [Postgres Json](http://www.postgresqltutorial.com/postgresql-json/)).