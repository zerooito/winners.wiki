# Criar Produtos

![adicionar](https://cloud.githubusercontent.com/assets/7466894/12221978/d510fea6-b794-11e5-80bc-8aad89f50b1c.png)

# Editar Produtos

![editar](https://cloud.githubusercontent.com/assets/7466894/12221974/b6a866de-b794-11e5-8fb8-28bf6147eb74.png)

# Listagem de Produtos

![produto](https://cloud.githubusercontent.com/assets/7466894/12221967/8e626058-b794-11e5-9dec-a350610bae36.png)

# Excluir Produtos

Na listagem cada produto tem um botão de excluir, todos os itens são desativados, porém ainda ficam registrados no banco de dados.

# Importação de Produtos

A importação de produtos é feita atráves de filas, a planilha sobe atráves de uma função de upload e grava na tabela "queue_products" para ser importada por tempo então o cron vai processar essa fila.