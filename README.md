F1 Drivers API 🏎️
Esta é uma API REST desenvolvida em Node.js e Express para gerenciar dados de pilotos e equipes da Fórmula 1. Este projeto foi criado como parte do meu aprendizado inicial em desenvolvimento Backend na FATEC-SP.

🚀 Tecnologias
Node.js & Express

Joi (Validação de dados)

UUID (Geração de IDs únicos)

ES Modules (import/export)

🛠️ Como executar
Clone o repositório.

No terminal, rode npm install para baixar as dependências.

Inicie o servidor com npm start.

A API rodará em http://localhost:3000/api/v1.

🛣️ Rotas Principais
Pilotos (/drivers)
GET /: Lista todos os pilotos (ordenados por pontuação).

GET /standings/:position: Retorna o piloto em uma posição específica do ranking.

POST /: Cadastra um novo piloto (Validação via Joi).

PUT /:id: Atualiza os dados de um piloto.

DELETE /:id: Remove um piloto.

Equipes (/teams)
GET /: Retorna o ranking de construtores calculado dinamicamente com base nos pontos dos pilotos.

📂 Estrutura do Projeto
O projeto segue uma estrutura organizada para facilitar a manutenção:

/routes: Definição dos endpoints.

data.js: Simulação de banco de dados local.

inputValidation.js: Camada de segurança e validação com Joi.

app.js: Ponto de entrada da aplicação.
