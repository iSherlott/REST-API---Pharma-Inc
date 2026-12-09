# Desafio de backend: API REST de usuários

Exercício de backend criado em 2021 para praticar uma API REST com persistência local, autenticação e tarefas agendadas. O projeto demonstra como organizar rotas, controladores, persistência e uma rotina de atualização de dados em Node.js.

- **Histórico:** primeiro commit em 28/08/2021. Versão original de 2021, preservada para consulta.
- **Dependências:** Express 4, body-parser 1, Axios 0.21, jsonwebtoken 8, node-schedule 2 e sqlite3 5. As versões resolvidas estão no `package-lock.json`.
- **Banco local versionado:** `db/database.db`, mantido sem alteração. Utilize uma cópia local para experimentos com escritas.
- **Licença:** a declaração ISC do `package.json` foi preservada.

## Executar localmente

```sh
npm ci
node serve.js
```

Use a porta informada no console. As dependências são da época do desafio e o projeto não declara uma versão mínima do Node.js. A execução não foi validada nesta revisão e não é recomendada em produção sem revisão de dependências e autenticação.

## Rotas de usuários

| Método | Caminho | Operação |
| --- | --- | --- |
| GET | `/users` | Listar registros |
| GET | `/users/:userId` | Consultar um registro |
| PUT | `/users/:userId` | Atualizar um registro |
| DELETE | `/users/:userId` | Excluir um registro |

As rotas usam o middleware de autenticação do projeto. Configure apenas credenciais próprias em um ambiente local de teste; nas instruções, use um placeholder como `<SEU_TOKEN_DE_TESTE>`. Não versione tokens ou chaves.

O script `npm test` é um marcador e ainda não executa testes automatizados.
