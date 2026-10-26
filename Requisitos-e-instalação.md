# Requisitos e instalação

## Requisitos

- Python 3.10 ou superior.
- `pip`, instalado junto com o Python.
- Acesso à internet para consultar os dados da OpenDota.
- Git, caso vá clonar o repositório.

Confira se o Python está instalado:

```bash
python --version
```

Em alguns sistemas, use:

```bash
python3 --version
```

## Obter o projeto

Se ainda não tiver o projeto em sua máquina, clone o repositório:

```bash
git clone https://github.com/ThiFAC/dota2-api.git
cd dota2-api
```

Se já tiver o projeto, abra o terminal na pasta que contém `requirements.txt`.

## Criar o ambiente virtual

Windows — PowerShell ou Prompt de Comando:

```bash
python -m venv .venv
```

macOS ou Linux:

```bash
python3 -m venv .venv
```

## Ativar o ambiente virtual

Windows — PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Windows — Prompt de Comando:

```bat
.venv\Scripts\activate.bat
```

macOS ou Linux:

```bash
source .venv/bin/activate
```

Quando o ambiente estiver ativo, normalmente aparecerá `(.venv)` no início da linha do terminal.

## Instalar as dependências

Com o ambiente virtual ativo, execute:

```bash
pip install -r requirements.txt
```

## Configurar variáveis de ambiente

Encontre o arquivo `.env.example` na raiz do projeto, use-o como referência para criar `.env` na raiz.

Exemplo ilustrativo:

```env
API_KEY=CHAVE_LOCAL_DE_TESTE
CORS_ORIGINS=http://localhost:3000,http://127.0.0.1:3000
```

Os nomes das variáveis precisam corresponder aos utilizados em `app/config.py` e `app/security.py`. Confira esses arquivos antes de usar o exemplo.