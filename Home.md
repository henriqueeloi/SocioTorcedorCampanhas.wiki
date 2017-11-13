Welcome to the SocioTorcedorCampanhas wiki!

Para a criação destes projetos foi utilizado as seguintes tecnologias:

- Java8
- Sring Boot
- Spring Hateos
- Spring Data JPA
- H2 - banco em memória

**Obs: Execute os projetos na sequencia definida ab abaixo:**

Segue link repostas dos questionamentos:
https://github.com/henriqueeloi/SocioTorcedorCampanhas/blob/master/respostas.doc

## Projeto Sócio Torcedor

Api para cadastramento de sócio torcedor:

## Link repositório

https://github.com/henriqueeloi/socioTorcedor.git
## Como executar

Usando o mavem utilize os comandos abaixo:   
mvn spring-boot:run  

O projeto vai ser executa na porta 8090 do Tomcat.

## HTTP states
Os códigos de status <a href="https://github.com/for-GET/know-your-http-well/blob/master/status-codes.md">comum de resposta HTTP </a> será usado nesta API.

## Media Types
application/json

## Endpoints
Link Postman: 
<a href="https://documenter.getpostman.com/view/575057/collection/77o1zvE"> Colletion Sócio Tocedor
</a>

### Listar Clubes 
GET /clubes/ HTTP/1.1  
Host: localhost:8090  
Content-Type: application/json

### Inclui um novo Clube
POST /clubes/ HTTP/1.1  
Host: localhost:8090  
Content-Type: application/json  

{
  "nome":"Corinthians"
}

### Retorna um clube
GET /planets/{id}
Host: localhost:8090  
Content-Type: application/json  

### Incluir um novo cliente 
POST /clientes/ HTTP/1.1  
Host: localhost:8090  
Content-Type: application/json

{
  "nomeCompleto":"Henrique Eloi",
  "email":"henrique@gmail.com",
  "dataNascimento":"1980-10-01",
  "timeCoracao":  {
    "id":"1"
  }
}

### Retornar um clube 
GET /clientes/{1} HTTP/1.1  
Host: localhost:8090  
Content-Type: application/json

### Retornar todas as Campanhas associadas ao Cliente
GET /clientes/{1}/campanhas HTTP/1.1  
Host: localhost:8090
Content-Type: application/json


