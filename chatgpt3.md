Esta rota é responsável por coletar informações do site para gerar um prompt no Chatbot3. Observe que apenas as informações são coletadas; o prompt é gerado por outro serviço.

### Request
``` Request
POST https://webcrawlerleadster.herokuapp.com/chatgpt3?url=<url>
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
    "chatgpt3": {
        "first_paragraph": "Você Ainda usa Formulários para Gerar Leads Online?",
        "first_title": "Formulários vs Leadster",
        "meta_description": "Descubra por que formulários não são .. a melhor ferramenta para gerar leads."
    },
    "status_code": 200,
    "ts": 8.013998985290527,
    "url": "https://leadster.com.br/formularios-vs-leadster/"
}
``` 

### Response 400
``` Response
{
    "erro": <msg_erro>,
    "url": <url>,
    "status_code": <code_erro>,
    "ts": 0.00000128
}
``` 