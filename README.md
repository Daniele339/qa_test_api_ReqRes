# 🧪 API Testing Project – ReqRes (Postman)

## 📌 Sobre o Projeto

Este projeto tem como objetivo demonstrar minhas habilidades em **testes de API** utilizando o Postman, aplicando boas práticas de QA como:

* Testes funcionais (positivo e negativo)
* Validação de contrato (JSON Schema)
* Validação de status code
* Testes de performance básica
* Organização de testes por contexto

A API utilizada foi a **ReqRes**, amplamente usada para prática de testes.

---

## 🚀 Tecnologias Utilizadas

* Postman
* JavaScript (scripts de teste)
* AJV (validação de JSON Schema)

---

## 📂 Estrutura da Collection

A collection foi organizada de forma clara e profissional:

### 🔐 Auth

* Login com sucesso
* Validação de token
* Validação de tempo de resposta

### 👥 Users

* Listagem de usuários (GET)
* Criação de usuário (POST)
* Exclusão de usuário (DELETE)

### ❌ Negative Tests

* Login com dados vazios
* Login sem email
* Login sem senha
* Login com dados inválidos

---

## ✅ Tipos de Testes Implementados

### ✔️ Testes Funcionais

* Validação de status code (200, 201, 204, 400, 401, 404)
* Validação de estrutura da resposta
* Validação de dados específicos

### ✔️ Testes de Contrato (Schema Validation)

Utilizando AJV para garantir que a resposta da API segue o contrato esperado.

Exemplo:

```javascript
const Ajv = require('ajv');
const ajv = new Ajv();

pm.test("Schema válido", function () {
    const validate = ajv.compile(schema);
    const valid = validate(pm.response.json());
    pm.expect(valid).to.be.true;
});
```

---

### ✔️ Testes Negativos

* Verificação de comportamento com dados inválidos
* Garantia de retorno de erro adequado

---

### ✔️ Teste de Performance Básica

```javascript
pm.test("Tempo de resposta aceitável", function () {
    pm.expect(pm.response.responseTime).to.be.below(1000);
});
```

---

## 🎯 Objetivo

Demonstrar na prática:

* Capacidade de estruturar testes de API
* Pensamento crítico como QA
* Validação de regras de negócio
* Garantia de qualidade através de testes automatizados no Postman

---

## 💡 Diferenciais deste Projeto

* Uso de **validação de contrato (AJV)**
* Organização clara e escalável da collection
* Cobertura de cenários positivos e negativos
* Validação de performance básica

---

## 📎 Como executar

1. Importar a collection no Postman
2. Configurar as variáveis de ambiente:

   * `base_url`
   * `api_key` (opcional)
3. Executar as requisições ou rodar via Collection Runner

---

## 👩‍💻 Sobre mim

Sou uma profissional em transição para a área de QA, focada em:

* Testes manuais e automatizados
* Qualidade de software
* Aprendizado contínuo

Este projeto faz parte do meu portfólio prático.

---



---

⭐ Se este projeto te ajudou ou chamou atenção, fique à vontade para dar um star!
