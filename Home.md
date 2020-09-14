# Documentação

## Telas

- Login
- Cadastro (terá um termo de aceite ou não o compartilhamento de dados) 
- Consulta(perfil do usuário, terá que tem um campo com o status de aceite ou não) 
- Listas de clientes que meus dados são compartilhados

## Logs  

- Dados compartilháveis com (id_usuario, data_aceite(timestamp), status(aceito, não aceito)) 
- Compartilhamento dos dados(id_empresa, timestamp, usuários(pode ser um array) , motivo)

## Trigger 

- No perfil, quando alterar o status (aceito / não aceito), cria um registro no log e dispara o gatilho.

## Banco de dados 

- Acho melhor fazer no relacional mesmo, não sei como faríamos para relacionar o usuário e empresas no NoSql. 

- Tabelas (usuário, empresa, logs)

______________________________________________________________________________________________________________________________________

Guilherme e Felipe tem como vocês fazerem a prototipação para a gente validar os campos e também os fluxos de usuários? 

Por exemplo, teremos que criar 3 personas (para entender o fluxo do sistema) 

- 1º o usuário clicou "não aceito" no momento do cadastro 
- 2º o usuario clicou "aceito" no momento do cadastro 
- 3º o usuário clicou "aceito" no momento do cadastro, mas desistiu de compartilhar (ou vice-versa)