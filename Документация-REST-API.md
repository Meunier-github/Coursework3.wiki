### Создание нового правила рекомендации
Request:
POST /rule
```
{
    "product_name": "Простой кредит", //Имя продукта, который мы рекомендуем
    "product_id": "ab138afb-f3ba-4a93-b74f-0fcee86d447f", //id продукта, который мы рекомендуем
    "product_text": "<текст рекомендации>",
    "rule": [
        {
            "query": "USER_OF",
            "arguments": [
                "CREDIT"
            ],
            "negate": true
        },
        {
            "query": "TRANSACTION_SUM_COMPARE_DEPOSIT_WITHDRAW",
            "arguments": [
                "DEBIT",
                ">"
            ],
            "negate": false
        },
        {
            "query": "TRANSACTION_SUM_COMPARE",
            "arguments": [
                "DEBIT",
                "DEPOSIT",
                ">",
                "100000"
            ],
            "negate": false
        }
    ]
} 
```

Response:
```
200 OK
{
		"id": "<некий сгенерированный id>"
    "product_name": "Простой кредит", //Имя продукта, который мы рекомендуем
    "product_id": "ab138afb-f3ba-4a93-b74f-0fcee86d447f", //id продукта, который мы рекомендуем
    "product_text": "<текст рекомендации>",
    "rule": [
        {
            "query": "USER_OF",
            "arguments": [
                "CREDIT"
            ],
            "negate": true
        },
        {
            "query": "TRANSACTION_SUM_COMPARE_DEPOSIT_WITHDRAW",
            "arguments": [
                "DEBIT",
                ">"
            ],
            "negate": false
        },
        {
            "query": "TRANSACTION_SUM_COMPARE",
            "arguments": [
                "DEBIT",
                "DEPOSIT",
                ">",
                "100000"
            ],
            "negate": false
        }
    ]
}
```
### Получение всех правил рекомендации
Request:
GET /rule

Request:
```
Response:
200 OK
{
    "data": [
        {
            "id": "<некий сгенерированный id>",
            "product_name": "Простой кредит",
            "product_id": "ab138afb-f3ba-4a93-b74f-0fcee86d447f",
            "product_text": "<текст рекомендации>",
            "rule": [
                {
                    "query": "USER_OF",
                    "arguments": [
                        "CREDIT"
                    ],
                    "negate": true
                },
                {
                    "query": "TRANSACTION_SUM_COMPARE_DEPOSIT_WITHDRAW",
                    "arguments": [
                        "DEBIT",
                        ">"
                    ],
                    "negate": false
                },
                {
                    "query": "TRANSACTION_SUM_COMPARE",
                    "arguments": [
                        "DEBIT",
                        "DEPOSIT",
                        ">",
                        "100000"
                    ],
                    "negate": false
                }
            ]
        },
        .... //Может содержать еще объекты
    ]
}
    
```
### Удаление правила
Request:
DELETE /rule/<product_id>
```
Response:
204 No Content
```
### Информация о количестве срабатываний правил
Request:
GET /rule/stats
```
Response
200 OK
{
"stats":[
{
"rule_id":"< id правила>",
"count":"< число срабатываний этого правила>"
},
{
"rule_id":"< id правила>",
"count":"< число срабатываний этого правила>"
}
]
}
```
### Сброс кеша рекомендаций
Request:
POST /management/clear-caches
```
Response

```

### Выдача рекомендаций пользователю
Request: GET /recommendation/<user_id>
```
Response:
200 OK
Content-Type: application/json
{
	"user_id": <user_id>,
	"recommendations": [
		{"name": <имя продукта>, "id": <id продукта>, "text": "текстовое описание продукта"},
		...
	]
}
```