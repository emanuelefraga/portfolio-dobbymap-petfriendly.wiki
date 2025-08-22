# 🐾 Plano de Teste - Dobby Map API
**Baseado na ISO-29119-3**

---

## 1. Épico e Estimativa Geral de Esforço em Testes

**Épico:** Gerenciamento de locais pet-friendly, usuários, favoritos e avaliações  
**Esforço:** Médio

---

## 2. User Stories e Estimativa de Esforço em Testes

| Código | Grupo de Endpoints | Descrição | Endpoints | Esforço |
|--------|--------------------|-----------|-----------|---------|
| US01 | Autenticação | Login de usuários | POST /api/auth/login | Baixo |
| US02 | Usuários | Cadastro e listagem de usuários | POST /api/users, GET /api/users, GET /api/users/{id} | Médio |
| US03 | Locais | Cadastro e listagem de locais | POST /api/places, GET /api/places, GET /api/places/{id} | Médio |
| US04 | Favoritos | Adicionar, remover e listar favoritos | POST /api/users/{id}/favorites/{placeId}, DELETE /api/users/{id}/favorites/{placeId}, GET /api/users/{id}/favorites | Médio |
| US05 | Avaliações | Cadastrar e listar avaliações de um local | POST /api/places/{id}/reviews, GET /api/places/{id}/reviews | Médio |

---

## 3. Condições de Teste e Camadas

### US01 – Autenticação

| ID | Condição | Resultado Esperado | Camada |
|----|----------|---------------------|--------|
| 1 | Login com credenciais válidas | Token JWT retornado | API |
| 2 | Login com senha inválida | Erro 401 - Unauthorized | API |
| 3 | Acessar rota protegida sem token | Erro 401 - Unauthorized | API |

### US02 – Usuários

| ID | Condição | Resultado Esperado | Camada |
|----|----------|---------------------|--------|
| 1 | Cadastro com dados válidos | Usuário cadastrado com sucesso | API |
| 2 | Cadastro com e-mail duplicado | Erro 400 - E-mail já cadastrado | API |
| 3 | Cadastro sem campos obrigatórios | Erro 400 - Campos obrigatórios | API |
| 4 | Listar todos os usuários | Lista de usuários | API |
| 5 | Buscar usuário por ID válido | Retornar dados do usuário | API |
| 6 | Buscar usuário por ID inexistente | Erro 404 | API |

### US03 – Locais

| ID | Condição | Resultado Esperado | Camada |
|----|----------|---------------------|--------|
| 1 | Cadastro com dados válidos | Local cadastrado com sucesso | API |
| 2 | Cadastro sem nome | Erro 400 - Nome obrigatório | API |
| 3 | Cadastro sem tipo | Erro 400 - Tipo obrigatório | API |
| 4 | Listagem de locais | Lista de locais cadastrados | API |
| 5 | Buscar local por ID válido | Local retornado | API |
| 6 | Buscar local por ID inexistente | Erro 404 | API |

### US04 – Favoritos

| ID | Condição | Resultado Esperado | Camada |
|----|----------|---------------------|--------|
| 1 | Adicionar local aos favoritos | Local adicionado | API |
| 2 | Remover local dos favoritos | Local removido | API |
| 3 | Listar favoritos do usuário | Lista de favoritos retornada | API |
| 4 | Adicionar favorito com ID inválido | Erro 400/404 | API |

### US05 – Avaliações

| ID | Condição | Resultado Esperado | Camada |
|----|----------|---------------------|--------|
| 1 | Cadastrar avaliação válida | Avaliação registrada | API |
| 2 | Cadastrar com nota inválida (string ou fora de 1-5) | Erro 400 | API |
| 3 | Avaliação sem nota | Erro 400 - Campo obrigatório | API |
| 4 | Listar avaliações do local | Lista de avaliações | API |
| 5 | Listar avaliações de local inexistente | Erro 404 | API |

---

## 4. Missões de Teste Exploratório

- Testar a integridade e retorno das mensagens em falhas de autenticação e cadastro.
- Avaliar manipulações incorretas no JSON enviado (tipos errados, campos extras etc.).
- Explorar o comportamento da API com múltiplas requisições concorrentes.
- Verificar consistência de dados entre diferentes usuários e locais.
- Verificar se avaliações influenciam ou alteram algum comportamento indireto da API.

---

## 5. Testes Não-Funcionais

| Tipo | Teste | Resultado Esperado |
|------|-------|---------------------|
| Performance | GET /api/places com 50 usuários simultâneos (via K6) | p(90) < 3000ms, max < 5000ms, http_req_failed < 1% |

---

## 6. Automação de Testes

**Ferramentas:** Mocha, Chai, Supertest

| ID | Condição | Resultado Esperado | Camada |
|----|----------|---------------------|--------|
| 1 | Cadastro de usuário | 201 Created | API |
| 2 | Login com sucesso | 200 OK + token | API |
| 3 | Criar local | 201 Created | API |
| 4 | Buscar locais | 200 OK + lista | API |
| 5 | Adicionar/remover favoritos | 200 OK | API |
| 6 | Criar avaliação | 201 Created | API |
| 7 | Buscar avaliações | 200 OK | API |

---

## 7. Mapeamento dos Dados de Teste

| Dado | Tipo | Responsável | Status |
|------|------|-------------|--------|
| Usuário padrão (Emanuele) | Dados mock | Emanuele | Ativo |
| Local padrão (Dobby Center) | Dados mock | Emanuele | Ativo |

> 📌 **Observação:** Para uso em Postman, os dados podem ser criados manualmente via endpoints, mas também existem dados em memória.

---

## 8. Defeitos Conhecidos

| ID | Defeito | Camada | Status |
|----|---------|--------|--------|
| BUG-001 | API permite cadastrar usuário duplicado | API | Aguardando correção |
| BUG-002 | API aceita avaliações com nota inválida (texto, > 5 ou < 1) | API | Corrigido |
