# Delete — DELETE /crud

Remove uma entidade pela rota `/crud`.

- Método: `DELETE /crud`
- Identificação por query string `id` ou por corpo com `key.id`

## Como identificar a entidade
Você tem duas opções equivalentes:

1) Query string:
```
DELETE /crud?entity=Product&id=42
```

2) Corpo JSON:
```json
{
  "entity": "Product",
  "key": { "id": 42 }
}
```

## Response
- Sucesso: `204 No Content` (sem corpo)
- Não encontrado: `404 Not Found`
  - Corpo: `{ "message": "Entity '<id>' was not found" }`

## Erros comuns
- `400 Bad Request`
  - `Payload must be a JSON object` (quando corpo inválido é enviado)
  - `Missing 'key' object` (quando nem `id` na query, nem `key.id` no corpo são informados)
- `401 Unauthorized`
  - `User is not authorized to perform Delete on <Entity>`
