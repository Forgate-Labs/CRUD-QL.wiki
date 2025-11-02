# Read — GET /crud

Consulta entidades pela rota única `/crud`.

- Método: `GET /crud`
- Query strings e/ou corpo JSON (opcional)

## Seleção de campos (select)
Você pode informar os campos de duas formas:

1) Via query string repetida:
```
GET /crud?entity=Product&select=id&select=name&select=price
```

2) Via corpo JSON (útil para filtros e includes):
```json
{
  "entity": "Product",
  "select": ["id", "name", "price"]
}
```

Quando `select` é omitido, todos os campos públicos são retornados (respeitando políticas de projeção quando existirem).

## Filtros (filter)
Filtros são expressos em JSON e convertidos para expressões LINQ. Exemplos:

```json
{
  "entity": "Product",
  "filter": {
    "and": [
      { "field": "price", "op": "gte", "value": 10 },
      { "field": "name", "op": "contains", "value": "Pro" }
    ]
  },
  "select": ["id", "name", "price"]
}
```

## Includes (joins) com select aninhado
Para incluir relacionamentos, use objetos dentro do `select` e habilite cada caminho no bootstrapping com `AllowInclude(...)`:

```json
{
  "entity": "Product",
  "select": [
    "id",
    "name",
    { "category": ["id", "title"] }
  ]
}
```

Erros relacionados a includes:
- `422 Unprocessable Entity` quando o include solicitado não foi permitido em `AllowInclude` ou o usuário não possui o papel necessário.
- `400 Bad Request` quando o caminho não é de navegação ou o campo é desconhecido.

## Response
Status esperado: `200 OK`.

```json
{
  "data": [
    { "id": 1, "name": "Keyboard", "price": 430.0 },
    { "id": 2, "name": "Mouse Pro", "price": 129.9 }
  ]
}
```

## Erros comuns
- `400 Bad Request`
  - `Payload must be a JSON object` (quando corpo inválido é enviado)
  - `Select entries must be strings or objects`
  - `Select include '<path>' must be an array`
  - `Validation failed` (ex.: validação de filtro via FluentValidation)
- `401 Unauthorized`
  - `User is not authorized to perform Read on <Entity>`
- `422 Unprocessable Entity`
  - `Include '<path>' is not allowed for the current user`

## Dicas
- Combine `select` via query string para requisições simples com filtros em corpo JSON quando precisar de mais expressividade.
