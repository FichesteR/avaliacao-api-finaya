# 🧪 # 🧪 Automação API com Postman – Avaliação técnica Finaya

Este repositório contém testes automatizados de API desenvolvidos no **Postman**, utilizando a API pública **JSONPlaceholder** como parte de um desafio técnico para a vaga de **QA Sênior**.

---

## 📌 Objetivo

Validar o comportamento dos endpoints de consulta de posts, garantindo:
- Retorno correto de status HTTP
- Validação de estrutura e campos obrigatórios
- Testes de contrato simples (tipos de dados)
- Cobertura de cenários positivos e negativos

---

## 🌐 API Utilizada

- **Base URL:** https://jsonplaceholder.typicode.com
- **Endpoints testados:**
  - `GET /posts`
  - `GET /posts/{id}`

---

## 🧱 Estrutura do Projeto

📁 avaliacao-api-finaya
 ├── 📄 Finaya - Teste de API.postman_collection.json  
 ├── 📄 Finaya - Teste de API.postman_environment.json
 └── 📄 README.md  

---

## ⚙️ Configuração do Environment

O projeto utiliza um **Environment do Postman** para facilitar a manutenção e reutilização dos testes.

### Variáveis configuradas:

| Variável  | Descrição                      | Valor |
|---------|----------------------------------|-------|
| baseUrl | URL base da API                  | https://jsonplaceholder.typicode.com |
| postId  | ID randômico no post utilizado nos testes  | randômico |

---

## ▶️ Como executar a Collection no Postman

### 1️⃣ Importar a Collection
1. Abrir o **Postman**
2. Clicar em **Import**
3. Selecionar o arquivo:
   `Finaya - Teste de API.postman_collection.json`

---

### 2️⃣ Importar o Environment
1. No Postman, clicar em **Import**
2. Selecionar o arquivo:
   `Finaya - Teste de API.postman_environment.json`

---

### 3️⃣ Selecionar o Environment
1. No canto superior direito do Postman, selecionar o environment:
   `Finaya - Teste de API`

---

### 4️⃣ Executar a Collection
1. Clicar nos **três pontos (⋯)** da collection
2. Selecionar **Run collection**
3. Clicar em **Run Finaya - Teste de API**
4. Aguardar a execução dos testes

---

### 5️⃣ Executar requisições individualmente
- As requisições também podem ser executadas manualmente clicando em **Send**
- Os resultados dos testes ficam disponíveis na aba **Tests**

---

## ✅ Cenários Positivos

### GET /posts
- Retorno com status 200
- Validação de lista de posts
- Verificação dos campos:
  - `userId`
  - `id`
  - `title`
  - `body`

### GET /posts/{id}
- Retorno com status 200
- Validação do ID retornado
- Verificação de estrutura e tipos de dados do contrato

---

## ❌ Cenários Negativos

- ID inexistente
- Retorno com status 404
- ID inexistente e Objeto vazio

---

## 🧠 Estratégia de Testes

- Uso de variáveis de ambiente
- Separação entre cenários positivos e negativos
- Nomenclatura clara e padronizada em português
- Validações focadas em contrato de API

---

## 🛠️ Ferramentas Utilizadas

- Postman
- JavaScript

---

## 👤 Autor

Projeto desenvolvido por **Vinícius Planellis**  
Avaliação técnica – QA Sênior

---

## ✅ Considerações Finais

Este projeto foi construído com foco em **clareza, organização e boas práticas de automação**, para atender aos requisitos propostos na avaliação técnica.