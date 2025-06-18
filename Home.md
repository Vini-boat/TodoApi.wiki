## Visão Geral

Este projeto consiste no desenvolvimento de uma **API para Gestão de Tarefas Colaborativas**, permitindo que usuários criem, editem, atribuam, comentem e concluam tarefas. A aplicação segue a **arquitetura MVC**, garantindo organização e desacoplamento entre camadas.

Foi utilizada a linguagem **Python** com o framework **FastAPI**, integrando **Swagger** para documentação automática, **SQLite** como banco de dados, e **Pytest** para testes automatizados. A segurança é tratada com **hashing de senhas** e **OAuth2 com escopos**.

### Funcionalidades Extras Implementadas

* **Comentários em Tarefas**: Suporte a criação, leitura e exclusão de comentários vinculados a usuários e timestamps via `/tasks/{id}/comments`.
* **Filtro Avançado de Tarefas**: Permite busca por múltiplos critérios como status, prioridade e data de vencimento, via `/tasks?status=done&priority=high&dueBefore=2025-06`.

### [Instruções de Instalação](https://github.com/Vini-boat/TodoApi/blob/main/README.md)

### [Architecture Decision Records](./Architecture%20Decision%20Records)

### [Referência da API](https://todoapi-vini-boat.readme.io/reference)

### Diagrama Entidade Relacionamento
![Diagrama ER](https://github.com/user-attachments/assets/e89c46b4-ef4d-4a05-8f55-294ab547cf43)
