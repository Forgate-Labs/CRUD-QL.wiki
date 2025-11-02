# Update — PUT /crud

Atualiza entidades que satisfazem uma condição através da rota `/crud`.

- Método: `PUT /crud`
- Corpo: JSON

## Payload de request
Exemplo atualizando `Product` pelo campo `id`:

```json
{
  "entity": "Product",
  "condition": { "field": "id", "op": "eq", "value": 42 },
  "update": { "description": "Low profile 60%", "price": 430.0 }
}
```

Observações:
- `entity` é obrigatório.
- `condition` é obrigatória e deve ser um objeto; o serviço constrói o predicado a partir dela.
- `update` é obrigatório; apenas campos graváveis e conhecidos são aplicados.

## Response
Status esperado em caso de sucesso: `200 OK`.

```json
{ "affectedRows": 1 }
```

Quando nenhuma entidade atende a condição:

```json
HTTP/1.1 404 Not Found
{ "message": "No entities matched the provided condition" }
```

## Erros comuns
- `400 Bad Request`
  - `Payload must be a JSON object`
  - `Missing 'condition' object for update operation`
  - `Missing 'update' object for update operation`
  - `Unable to convert value for '<field>'`
  - `Validation failed` (após aplicar o update, validadores de Update são executados)
- `401 Unauthorized`
  - `User is not authorized to perform Update on <Entity>`
