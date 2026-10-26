# Execução e configuração

## Iniciar a API

Na pasta raiz do projeto, com o ambiente virtual ativo, execute:

```bash
uvicorn app.main:app --reload
```

A API estará disponível em:

```text
http://127.0.0.1:8000
```

A documentação interativa do FastAPI estará em:

```text
http://127.0.0.1:8000/docs
```

Mantenha o terminal do backend aberto enquanto utiliza a aplicação.

## Iniciar o frontend

Abra outro terminal e entre na pasta `frontend`:

```bash
cd frontend
```

Inicie um servidor local:

```bash
python -m http.server 3000
```

No navegador, abra:

```text
http://localhost:3000
```

Para criar, editar ou excluir builds, informe a API key configurada localmente no backend.

## Montar uma build

1. Pesquise e selecione um herói.
2. Abra a opção para montar uma build.
3. Filtre os itens pelo nome e marque os que deseja incluir. É possível selecionar vários itens.
4. Selecione as habilidades e passivas disponíveis.
5. Informe o nome da build e, se desejar, uma descrição.
6. Salve a build. As operações de escrita exigem uma API key válida.

## Endpoints principais

| Método | Endpoint | Descrição |
|---|---|---|
| `GET` | `/api/v1/heroes` | Lista heróis |
| `GET` | `/api/v1/heroes/{hero_id}` | Consulta um herói |
| `GET` | `/api/v1/heroes/{hero_id}/abilities` | Consulta habilidades do herói |
| `GET` | `/api/v1/heroes/items` | Lista itens com imagens |
| `GET` | `/api/v1/builds` | Lista builds |
| `GET` | `/api/v1/builds/{build_id}` | Consulta uma build |
| `POST` | `/api/v1/builds` | Cria uma build |
| `PATCH` | `/api/v1/builds/{build_id}` | Atualiza uma build |
| `DELETE` | `/api/v1/builds/{build_id}` | Exclui uma build |

As operações `POST`, `PATCH` e `DELETE` exigem o cabeçalho `X-API-Key`. Consulte `/docs` para conferir os parâmetros e schemas atuais.

## Banco de dados

As builds são armazenadas localmente no SQLite. O arquivo do banco é `dota2.db`, se esse for o nome configurado no projeto.

## CORS

A origem do frontend precisa estar permitida na configuração CORS do FastAPI. Para a execução local descrita nesta página, as origens são:

```text
http://localhost:3000
http://127.0.0.1:3000
```

Se alterar o endereço ou a porta do frontend, ajuste a configuração CORS e reinicie a API.

CORS controla as requisições feitas pelo navegador; não substitui a autenticação por API key.

> Não exponha uma API key privada dentro do código de um frontend publicado. O campo de chave da interface é indicado para testes locais.