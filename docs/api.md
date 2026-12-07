# API

Todas as rotas têm o prefixo `/api`.

**Documentação interativa (Swagger):** com a API rodando, acesse **http://localhost:3000/api/docs**. Faça login, clique em **Authorize**, cole o token e teste as rotas pelo navegador, inclusive o download do PDF. A especificação OpenAPI em JSON fica em `/api/docs-json`.

| Método | Rota                 | Acesso      | Descrição                                           |
| ------ | -------------------- | ----------- | --------------------------------------------------- |
| POST   | `/auth/register`     | público     | Cadastro (role `USER`)                              |
| POST   | `/auth/login`        | público     | Retorna `{ accessToken }` (expira em 24h)           |
| GET    | `/documents`         | USER, ADMIN | Lista documentos ativos                             |
| GET    | `/documents/:id`     | USER, ADMIN | Detalhe do documento                                |
| GET    | `/documents/:id/pdf` | USER, ADMIN | **PDF com o CPF do usuário do token**               |
| POST   | `/documents`         | ADMIN       | Cria documento                                      |
| PATCH  | `/documents/:id`     | ADMIN       | Atualiza campos enviados                            |
| DELETE | `/documents/:id`     | ADMIN       | Desativa (soft delete)                              |
| GET    | `/users`             | ADMIN       | Lista usuários com CPF mascarado (`529.***.***-25`) |

Exemplo:

```bash
TOKEN=$(curl -s -X POST localhost:3000/api/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"admin@example.com","password":"admin12345"}' | jq -r .accessToken)

curl -OJ -H "Authorization: Bearer $TOKEN" localhost:3000/api/documents/seed-material-longo/pdf
# salva documento-seed-material-longo-529-25.pdf
```

Erros de negócio seguem um formato único:

```json
{
  "statusCode": 409,
  "code": "EMAIL_OR_CPF_IN_USE",
  "message": "Email ou CPF já cadastrado"
}
```
