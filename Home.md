# API de Heróis e Builds de Dota 2

Projeto desenvolvido com FastAPI para consultar dados de heróis, itens e habilidades de Dota 2 e criar builds personalizadas.

A aplicação é composta por uma API Python, uma interface web simples e um banco SQLite para persistir as builds.

## O que o projeto faz

- Consulta heróis e imagens usando a OpenDota.
- Exibe itens em uma lista filtrável e permite selecionar vários para uma build.
- Consulta habilidades e exibe seus ícones.
- Permite selecionar habilidades passivas quando identificadas nos dados da API.
- Cria, consulta, edita e exclui builds personalizadas.
- Protege as operações de escrita por meio de `X-API-Key`.

## Documentação

- [Requisitos e instalação](Requisitos-e-instalacao)
- [Execução e configuração](Execucao-e-configuracao)
- [Solução de problemas](Solucao-de-problemas)

## Tecnologias

- Python e FastAPI
- SQLAlchemy e SQLite
- Pydantic
- OpenDota API
- HTML, CSS e JavaScript