Esta rota é responsável por coletar informações do site para gerar um prompt no Chatbot3. Observe que apenas as informações são coletadas; o prompt é gerado por outro serviço.

### Request
``` Request
http://localhost:5000/chatgpt3?url=<url>
```
* **url**: Url do site a ser analisado 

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
    "status_code": 400,
    "ts": 0.00000128
}
``` 