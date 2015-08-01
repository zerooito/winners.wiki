Neste documento você vai encontrar a explicação de como consumir a API de cliente.

Primeiro de tudo é o endpoint, nosso endpoint padrão é este.

http://api.ciawn.com.br/api/client

Para autenticação do seu usuário você deve passar o seu email e senha como parâmetro get na url.

Exemplo

http://api.ciawn.com.br/api/client/?email=seu@email.com&senha=123456

### Recuperando os dados de um cliente (GET)

http://api.ciawn.com.br/api/client/{id_do_cliente}/?email=seu@email.com&senha=123456

**Resposta:** JSON com os dados do cliente passado na url

### Recuperando todos os clientes (GET)
http://api.ciawn.com.br/api/client/?email=seu@email.com&senha=123456

**Resposta:** JSON com todos os clientes cadastrados na sua conta

### Recuperando cliente pelo e-mail e senha (POST)
http://api.ciawn.com.br/api/client/?email=seu@email.com&senha=123456

Parâmetros
* email *
* senha *

**Resposta:** JSON com o resultado true ou false;

### Adicionando novos clientes (POST)

http://api.winnersdesenvolvimento.com.br/api/client/?email=seu@email.com&senha=123456

Parâmetros

* nome1 *
* nome2 *
* email *
* documento1
* documento2
* senha 
* data_de_nascimento, formato (YYYY-MM-DD)

**Resposta:** JSON com os dados inseridos.

### Editando clientes (PUT)

http://api.winnersdesenvolvimento.com.br/api/client/{id_cliente}/?email=seu@email.com&senha=123456

Parâmetros

* nome1 
* nome2 
* email 
* documento1
* documento2
* senha 
* data_de_nascimento, formato (YYYY-MM-DD)

**Resposta:** JSON com os dados atualizados.

### Removendo clientes (DELETE)

http://api.winnersdesenvolvimento.com.br/api/client/{id_cliente}/?email=seu@email.com&senha=123456

**Resposta:** JSON com o resultado da operação.