# Base FastAPI + Django

Só o ambiente, sem nenhum projeto criado.

| Comando | O que faz |
|---|---|
| `pipenv install --dev` | instala tudo, com as versões do `Pipfile.lock` |
| `pipenv shell` | entra no ambiente (`exit` para sair) |
| `pipenv run pytest` | roda os testes |
| `pipenv install nome` | acrescenta um pacote |

Use sempre `pipenv install`, não `pip install`: assim o pacote fica registrado no `Pipfile`.

## Quando for começar

- Django: `pipenv run django-admin startproject config .`
- FastAPI, com um `main.py` que tenha `app = FastAPI()`: `pipenv run uvicorn main:app --reload`
