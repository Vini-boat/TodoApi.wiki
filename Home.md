Claro! Aqui está uma versão resumida, clara e objetiva da introdução do trabalho:

---

## 📌 Visão Geral

Este projeto consiste no desenvolvimento de uma **API para Gestão de Tarefas Colaborativas**, permitindo que usuários criem, editem, atribuam, comentem e concluam tarefas. A aplicação segue a **arquitetura MVC**, garantindo organização e desacoplamento entre camadas.

Foi utilizada a linguagem **Python** com o framework **FastAPI**, integrando **Swagger** para documentação automática, **SQLite** como banco de dados, e **Pytest** para testes automatizados. A segurança é tratada com **hashing de senhas** e **OAuth2 com escopos**.

### 🔧 Funcionalidades Extras Implementadas

* **Comentários em Tarefas**: Suporte a criação, leitura e exclusão de comentários vinculados a usuários e timestamps via `/tasks/{id}/comments`.
* **Filtro Avançado de Tarefas**: Permite busca por múltiplos critérios como status, prioridade e data de vencimento, via `/tasks?status=done&priority=high&dueBefore=2025-06`.

### 🚀 Instruções de Instalação

1. Clone o repositório e entre na pasta do projeto
   `git clone <url> && cd <pasta>`
2. Crie e ative um ambiente virtual
   `python -m venv venv && source venv/bin/activate`
3. Instale as dependências
   `pip install -r requirements.txt`
4. Execute a aplicação
   `uvicorn main:app --reload`
5. Acesse a documentação em
   `http://localhost:8000/docs`

# Sumario
https://github.com/Vini-boat/TodoApi/wiki/Architecture-Decision-Records#sumario

