Api para cadastramento de sócio torcedor:

## Tecnologias utilizadas:

- Java8
- Sring Boot
- Spring Hateos
- Spring Data JPA
- H2 - banco em memória

**Obs: Execute os projetos na sequencia definida ab abaixo:**

Segue link repostas dos questionamentos:
https://github.com/henriqueeloi/SocioTorcedorCampanhas/blob/master/respostas.doc

## Link repositório

https://github.com/henriqueeloi/campanhas
## Como executar

Usando o mavem utilize os comandos abaixo:   
mvn spring-boot:run  

O projeto vai ser executa na porta 8080 do Tomcat.

## HTTP states
Os códigos de status <a href="https://github.com/for-GET/know-your-http-well/blob/master/status-codes.md">comum de resposta HTTP </a> será usado nesta API.

## Media Types
application/json

## Endpoints
Link Postman: 
<a href="https://documenter.getpostman.com/view/575057/collection/77o2KiQ"> Colletion Api de Campanhas
</a>

### Listar Campanhas 
GET /campanhas/ HTTP/1.1  
Host: localhost:8080  
Content-Type: application/json

### Inclui nova Campanha
POST /campanhas/ HTTP/1.1  
Host: localhost:8080  
Content-Type: application/json  

{
  "nome":"Campanha Timão",
  "idTimeCoracao":"1", 
  "dataInicioVigencia":"2017-11-01T23:59:00",
  "dataFimVigencia":"2017-11-13T23:59:00"
}

### Retorna uma campanha
GET /campanhas/{id}
Host: localhost:8090  
Content-Type: application/json  




