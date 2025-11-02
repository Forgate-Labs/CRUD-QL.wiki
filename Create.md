# Create — POST /crud

Executa criação de entidades pela rota única `/crud`.

- Método: `POST /crud`
- Corpo: JSON
- Conteúdo: `application/json`

## Payload de request
Exemplo criando `Product` e retornando campos específicos:

```json
{
  "entity": "Product",
  "input": {
    "name": "Mouse Pro",
    "description": "Wireless",
    "price": 129.9,
    "currency": "USD"
  },
  "returning": ["id", "name", "description", "price", "currency"]
}
``

Observações:
- `entity` é obrigatório.
- `input` é obrigatório e deve conter apenas campos conhecidos do tipo.
- `returning` é opcional; quando omitido, todos os campos públicos são retornados (respeitando políticas de projeção/mascaração se configuradas).

## Response
Status esperado em caso de sucesso: `201 Created`.

```json
{
  "data": {
    "id": 42,
    "name": "Mouse Pro",
    "description": "Wireless",
    "price": 129.9,
    "currency": "USD"
  }
}
```

## Erros comuns
- `400 Bad Request`
  - `Payload must be a JSON object`
  - `Missing 'input' object for create operation`
  - `Unknown fields in payload` (lista de `fields` não reconhecidos)
  - `Validation failed` (integração com FluentValidation)
- `401 Unauthorized`
  - `User is not authorized to perform Create on <Entity>` (quando política de autorização restringe o Create)

## Notas
- Regras de autorização e projeção de campos podem restringir o que volta no `data` (máscara), conforme políticas definidas para a entidade.
