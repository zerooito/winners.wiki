Neste documento você vai encontrar a explicação de como consumir a API de parentes.

Essa api necessita dos dados de clientes para ser consumida.

Primeiro de tudo é o endpoint, nosso endpoint padrão é este.

`http://www.ciawn.com.br/api/parent/{"Aqui você coloca o id do cliente que é administrador dos parentes"}`

Para autenticação do seu usuário você deve passar o seu email e senha como parâmetro get na url.

Exemplo

`http://www.ciawn.com.br/api/parent/{id_cliente}/?email=seu@email.com&senha=123456`

### Recuperando os dados de um parente (GET)

`http://www.ciawn.com.br/api/parent/{id_do_cliente}/{id_do_parente}/?email=seu@email.com&senha=123456`

**Resposta:** JSON com os dados do parente passado na url

### Recuperando todos os parentes, de acordo com um cliente administrador (GET)
`http://www.ciawn.com.br/api/parent/{id_do_cliente}/?email=seu@email.com&senha=123456

**Resposta:** JSON com todos os parentes cadastrados para aquele cliente

### Recuperando parente pelo login e senha (POST)
`http://www.ciawn.com.br/api/parent/{id_do_cliente}/?email=seu@email.com&senha=123456`

Parâmetros
* login *
* senha *

**Resposta:** JSON com o resultado true ou false;

### Adicionando novos parentes (POST)

`http://www.ciawn.com.br/api/parent/{id_do_cliente}/?email=seu@email.com&senha=123456`

Parâmetros

* cliente_id *
* login *
* senha *

**Resposta:** JSON com os dados inseridos.

### Editando parentes (PUT)

`http://www.ciawn.com.br/api/parent/{id_cliente}/{id_parente}/?email=seu@email.com&senha=123456`

Parâmetros

* cliente_id 
* login 
* senha 

**Resposta:** JSON com os dados atualizados.

### Removendo parentes (DELETE)

`http://www.ciawn.com.br/api/parent/{id_cliente}/{id_parente}/?email=seu@email.com&senha=123456`

**Resposta:** JSON com o resultado da operação.