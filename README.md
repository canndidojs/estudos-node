# estudos-node

API para cadastro de carros, com Node.js, Fastify e Postgres ([Neon](https://neon.tech)). É minha segunda API, feita junto com o Diego Fernandes, da Rocketseat ([vídeo](https://youtube.com/watch?v=hHM-hr9q4mo)).

## Como rodar

Crie um arquivo `.env`:

```env
PGHOST=
PGDATABASE=
PGUSER=
PGPASSWORD=
ENDPOINT_ID=
```

Depois:

```bash
npm install
node create-table.js   # cria a tabela, só na primeira vez
npm run dev            # ou npm start
```

A porta padrão é 3000 (variável `PORT`).

## Rotas

| Método | Rota | Descrição |
| ------ | ---- | --------- |
| POST | `/cars` | Cadastra um carro |
| GET | `/cars?search=` | Lista os carros, com busca opcional pelo título |
| PUT | `/cars/:id` | Atualiza um carro |
| DELETE | `/cars/:id` | Exclui um carro |

Corpo do POST e do PUT:

```json
{ "title": "Ford", "description": "à venda", "mileage": 100000 }
```

`mileage` (quilometragem) aceita apenas números. Há exemplos de requisição em `routes.http`.
