# Gestão de Consultas - API REST (Backend)

Bem-vindo à documentação do Backend do sistema de Gestão de Consultas.

Este repositório contém a API REST responsável por processar as regras de negócio, gerenciar os dados em banco e garantir a segurança nas operações de agendamento de consultas médicas.

## 🛠 Arquitetura e Tecnologias
A API foi estruturada de forma escalável, utilizando as seguintes tecnologias:
* **Plataforma:** Node.js (v18)
* **Linguagem:** TypeScript
* **Framework Web:** Express
* **Banco de Dados:** MongoDB (utilizando Mongoose)
* **Testes:** Jest (Testes unitários e de integração)
* **Documentação de API:** Swagger
* **Hospedagem:** Render

A arquitetura separa as responsabilidades entre *Controllers* (entrada de requisições), *Services* (regras de negócio) e *Models* (banco de dados).