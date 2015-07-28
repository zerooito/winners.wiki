Neste documento você vai encontrar a explicação de como consumir a API de cliente.

Primeiro de tudo é o endpoint, nosso endpoint padrão é este.

http://api.winnersdesenvolvimento.com.br/api/client

Para autenticação do seu usuário você deve passar o seu email e senha como parâmetro get na url.

Exemplo

http://api.winnersdesenvolvimento.com.br/api/client/?email=seu@email.com&senha=123456

### Recuperando os dados de um cliente (GET)

http://api.winnersdesenvolvimento.com.br/api/client/{id_do_cliente}/?email=seu@email.com&senha=123456

### Recuperando todos os clientes (GET)
http://api.winnersdesenvolvimento.com.br/api/client/?email=seu@email.com&senha=123456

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
