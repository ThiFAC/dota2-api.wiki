# Solução de problemas

## `uvicorn` não é reconhecido

Confirme se o ambiente virtual está ativo e se as dependências foram instaladas:

```bash
pip install -r requirements.txt
```

Se necessário, inicie o servidor pelo Python:

```bash
python -m uvicorn app.main:app --reload
```

## Não consigo conectar à API

- Confirme que o backend está rodando.
- Confira o endereço da API configurado na interface.
- Acesse `http://127.0.0.1:8000/docs` para verificar se o servidor responde.
- Confira se a porta 8000 está disponível.

## Erro de CORS no navegador

- Confira o endereço completo do frontend, incluindo protocolo e porta.
- Verifique se essa origem está permitida na configuração CORS do FastAPI.
- Reinicie o backend após alterar as configurações.
- Na ferramenta de desenvolvedor do navegador, abra a aba Network/Rede e confira a requisição `OPTIONS`.

## Resposta HTTP 401

As rotas de criação, edição e exclusão de builds exigem `X-API-Key`.

- Confira se a chave informada corresponde à configuração local do backend.
- Não compartilhe a chave em capturas ou no repositório.
- As consultas GET não devem exigir essa chave, conforme a configuração descrita para o projeto.

## Resposta HTTP 404

O recurso solicitado não foi encontrado.

- Para uma build, confirme que o ID existe e que a build não foi excluída.
- Para um herói, confira se o ID foi informado corretamente.
- Consulte `/docs` para confirmar o caminho da rota.

## Resposta HTTP 422

A API recebeu dados que não passaram pela validação.

Confira os campos enviados, especialmente:

- `name`: deve respeitar o tamanho mínimo e máximo configurado.
- `hero_id`: deve ser um identificador válido e positivo.
- `items`, `skill_order` e `passive_abilities`: devem ser listas.
- `description`: deve respeitar o limite definido no schema.

## Heróis, itens ou habilidades não carregam

- Confira a conexão com a internet.
- Teste a rota correspondente em `/docs`.
- Verifique as mensagens exibidas no terminal do backend.
- Como esses dados dependem da OpenDota, uma falha externa pode impedir a consulta.

## Erro relacionado ao banco de dados

Se o esquema do banco foi criado antes da inclusão de `passive_abilities`, a tabela pode não ter essa coluna.

- Faça uma cópia de segurança do banco.
- Execute o script de migração do projeto, se estiver disponível.
- Reinicie a API e teste novamente.

Não exclua `dota2.db` se precisar manter as builds salvas.