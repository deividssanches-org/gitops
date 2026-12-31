# gitops

Manifestos Kubernetes do cardapio-app, sincronizados pelo ArgoCD a partir de
`apps/cardapio-app/` (base + overlays `develop`, `staging` e `main` via
Kustomize). O PostgreSQL é comum a todos os ambientes e fica no namespace
`postgres`; cada ambiente tem seu próprio database e usuário nele.

## Provisionamento do banco (Job PreSync)

Antes de cada sync, o ArgoCD executa o Job `db-provision`
(`apps/cardapio-app/base/db-provision-job.yaml`, hook `PreSync`). Ele garante,
de forma idempotente, que existem no PostgreSQL:

- a role do ambiente, com `LOGIN` e a senha do Secret `cardapio-app-env`
  (`DB_USERNAME`/`DB_PASSWORD`);
- o database extraído do `DB_URL` do ConfigMap `cardapio-app-config`
  (ex.: `cardapio-dev`, `cardapio-stg`, `cardapio-prd`), com owner sendo o
  usuário da aplicação e privilégios completos.

Não é mais necessário criar usuário, senha e database na mão. Ambiente novo =
overlay novo com ConfigMap/Secret próprios; o primeiro sync provisiona o
banco. Para trocar a senha da aplicação, basta atualizar o Secret
`cardapio-app-env` do ambiente e fazer um novo sync: o Job reaplica a senha
no PostgreSQL com `ALTER ROLE`.

### Pré-requisito: Secret `postgres-admin` (manual, fora do git)

O Job conecta como administrador do PostgreSQL usando um Secret chamado
`postgres-admin`, que precisa existir **em cada namespace da aplicação**
(`cardapio-app-dev`, `cardapio-app-staging`, `cardapio-app-prd`). Ele é
criado manualmente, uma única vez por namespace, com a mesma credencial
administrativa do Secret `postgres-secret` do namespace `postgres` — e
**nunca** deve ser versionado neste repositório:

```bash
kubectl create secret generic postgres-admin \
  -n cardapio-app-dev \
  --from-literal=POSTGRES_USER='<usuario-admin-do-postgres>' \
  --from-literal=POSTGRES_PASSWORD='<senha-admin-do-postgres>'
```

Repita trocando o namespace para `cardapio-app-staging` e
`cardapio-app-prd`. A aplicação em si continua usando só a credencial dela
(`cardapio-app-env`); a credencial administrativa fica restrita ao Job de
provisionamento.
