# Payloads — Requests e Responses

Este guia resume o formato dos payloads de entrada (request) e saída (response) aceitos/retornados pela rota única `/crud`.

Para exemplos detalhados e erros específicos, consulte também:
- [Create](Create.md)
- [Read](Read.md)
- [Update](Update.md)
- [Delete](Delete.md)

## Convenções gerais
- Campo `entity` identifica o tipo (ex.: `"Product"`).
- Nomes de campos usam `camelCase` por convenção, mas o serviço aceita também o nome exato da propriedade pública.
- Erros retornam um objeto com `message` e, quando aplicável, um mapa `errors` com detalhes de validação.
- Autorização baseada em papéis/atributos pode restringir operações e projeções de campos (máscara de valores).

## Create — POST /crud
Request:
```json
{
  "entity": "Product",
  "input": { "name": "Mouse Pro", "description": "Wireless", "price": 129.9, "currency": "USD" },
  "returning": ["id", "name", "description", "price", "currency"]
}
```
Response (201 Created):
```json
{
  "data": { "id": 42, "name": "Mouse Pro", "description": "Wireless", "price": 129.9, "currency": "USD" }
}
```
Notas:
- `returning` é opcional; sem ele, retorna todos os campos (sujeito a políticas de projeção/mascaração).

## Read — GET /crud
Request via query string:
```
GET /crud?entity=Product&select=id&select=name&select=price
```
Request via corpo JSON (com filtro e includes):
```json
{
  "entity": "Product",
  "filter": { "and": [ { "field": "price", "op": "gte", "value": 10 } ] },
  "select": ["id", "name", { "category": ["id", "title"] }]
}
```
Response (200 OK):
```json
{
  "data": [ { "id": 1, "name": "Keyboard" }, { "id": 2, "name": "Mouse Pro" } ]
}
```
Notas:
- `select` é opcional; sem ele, retorna todos os campos.
- Includes exigem configuração prévia via `AllowInclude` e podem depender de papéis.

## Update — PUT /crud
Request:
```json
{
  "entity": "Product",
  "condition": { "field": "id", "op": "eq", "value": 42 },
  "update": { "description": "Low profile 60%", "price": 430.0 }
}
```
Response (200 OK):
```json
{ "affectedRows": 1 }
```
Notas:
- Quando nenhuma entidade corresponde: `404 Not Found` com `{ "message": "No entities matched the provided condition" }`.

## Delete — DELETE /crud
Request por query string:
```
DELETE /crud?entity=Product&id=42
```
Ou via corpo JSON:
```json
{ "entity": "Product", "key": { "id": 42 } }
```
Response:
- Sucesso: `204 No Content`
- Não encontrado: `404 Not Found` com `{ "message": "Entity '<id>' was not found" }`

## Tratamento de erros e validação
- `400 Bad Request`
  - JSON inválido, campos desconhecidos, erros de conversão de tipos, validação (FluentValidation).
- `401 Unauthorized`
  - Usuário não autorizado conforme políticas.
- `422 Unprocessable Entity`
  - Includes solicitados e não permitidos para o usuário/caminho.
