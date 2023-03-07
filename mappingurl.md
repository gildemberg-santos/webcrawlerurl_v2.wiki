Esta rota é responsável por coletar todos os links do site

### Request
``` Request
POST https://webcrawlerleadster.herokuapp.com/mappingurl?url=<url>&limit=<limit>
```

### Headers
``` Headers
{ 
    "Content-Type": "application/json"
}
```

### Response 200
``` Response
{
    "mapping_url": {
        "urls": [
            "https://leadster.com.br",
            "https://leadster.com.br/geracao-de-orcamentos-b2b",
            "https://leadster.com.br/preco",
            "https://leadster.com.br/contato",
            "https://leadster.com.br/estudo-de-caso"
        ]
    },
    "url": "https://leadster.com.br",
    "ts": 0.254955776,
    "status_code": 200
}
``` 

### Response 400
``` Response
{
    "erro": <msg_erro>,
    "url": <url>,
    "status_code": 400,
    "ts": 0.00000128
}
``` 

### Response 404
``` Response
{
    "erro": <msg_erro>,
    "url": <url>,
    "status_code": 404,
    "ts": 0.00000128
}
``` 