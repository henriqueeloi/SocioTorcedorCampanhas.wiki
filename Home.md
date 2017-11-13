Welcome to the SocioTorcedorCampanhas wiki!

Para a criação destes projetos foi utilizado as seguintes tecnologias:

- Java8
- Sring Boot
- Spring Hateos
- Spring Data JPA
- H2 - banco em memória

Segue link repostas dos questionamentos:
https://github.com/henriqueeloi/SocioTorcedorCampanhas/blob/master/respostas.doc

## Projeto Sócio Torcedor

Api para cadastramento de sócio torcedor:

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

### Listar Clubes Existes 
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

### Retorna todos os planetas
GET /planets/ HTTP/1.1  
Host: localhost:8080  

### Retorna um planeta
GET /planets/{name}
Host: localhost:8080  

### Inclui uma nova sonda em um planeta
POST /planets/Marte/sondas/sonda1 HTTP/1.1  
Host: localhost:8080  
Content-Type: application/json  

{  
  "direction": "NORTH",  
  "coordinate": {  
    "x": 1,  
    "y": 2  
  }  
}

### Retorna uma sonda
GET /sondas/sonda1 HTTP/1.1  
Host: localhost:8080  

### Exclui uma Sonda
DELETE /sondas/{name} HTTP/1.1  
Host: localhost:8080  

### Exclui um planeta
DELETE /planets/{name}  
Host: localhost:8080  

### Enviar instrucoes
POST /sondas/sonda1/instructions HTTP/1.1  
Host: localhost:8080  
Content-Type: application/json  

[  
  "LEFT",  
  "MOVE",  
  "LEFT",  
  "MOVE",  
  "LEFT",  
  "MOVE",  
  "LEFT",  
  "MOVE",  
  "MOVE"  
]



