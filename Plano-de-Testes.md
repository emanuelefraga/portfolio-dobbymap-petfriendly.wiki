# 🐕 Plano de Teste - Dobby Map API
**Baseado na ISO-29119-3**

---

## 1. Épico e Estimativa Geral de Esforço em Testes
**Épico:** Gerenciamento de locais pet-friendly, usuários, favoritos e avaliações  
**Esforço:** Médio

---

## 2. User Stories e Estimativa de Esforço em Testes

| Código | Grupo de Endpoints | Descrição | Endpoints | Esforço |
|--------|------------------|-----------|-----------|---------|
| US01 | Autenticação | Login de usuários | [POST /api/auth/login](http://localhost:3009/api-docs/#/Auth/post_api_auth_login) | Baixo |
| US02 | Usuários | Cadastro de usuários | [POST /api/users](http://localhost:3009/api-docs/#/Users/post_api_users) | Baixo |
| US03 | Locais | Cadastro de locais | [POST /api/places](http://localhost:3009/api-docs/#/Places/post_api_places) | Médio |
| US04 | Locais | Listagem de locais | [GET /api/places](http://localhost:3009/api-docs/#/Places/get_api_places) | Médio |
| US05 | Favoritos | Adicionar/Remover favoritos | [POST /api/users/{id}/favorites/{placeId}](http://localhost:3009/api-docs/#/Favorites/post_api_users__id__favorites__placeId_), [DELETE /api/users/{id}/favorites/{placeId}](http://localhost:3009/api-docs/#/Favorites/delete_api_users__id__favorites__placeId_) | Médio |
| US06 | Favoritos | Listar favoritos do usuário | [GET /api/users/{id}/favorites](http://localhost:3009/api-docs/#/Favorites/get_api_users__id__favorites) | Médio |
| US07 | Avaliações | Cadastrar avaliações | [POST /api/places/{id}/reviews](http://localhost:3009/api-docs/#/Reviews/post_api_places__id__reviews) | Médio |
| US08 | Avaliações | Listar avaliações de um local | [GET /api/places/{id}/reviews](http://localhost:3009/api-docs/#/Reviews/get_api_places__id__reviews) | Médio |

---

## 3. Condições de Teste e Camadas

### US01 – Autenticação ([POST /api/auth/login](http://localhost:3009/api-docs/#/Auth/post_api_auth_login))

| ID | Condição | Resultado Esperado | Camada |
|----|----------|-----------------|--------|
| 1 | Login com credenciais válidas | Token JWT retornado | API |
| 2 | Login com senha inválida | Erro 401 - Unauthorized | API |
| 3 | Acessar endpoint protegido sem token | Erro 401 - Unauthorized | API |

### US02 – Usuários ([POST /api/users](http://localhost:3009/api-docs/#/Users/post_api_users))

| ID | Condição | Resultado Esperado | Camada |
|----|----------|-----------------|--------|
| 1 | Cadastro com dados válidos | Usuário cadastrado com sucesso | API |
| 2 | Cadastro com e-mail já existente | Erro 400 - E-mail já cadastrado | API |
| 3 | Cadastro sem campos obrigatórios | Erro 400 - Campos obrigatórios | API |

### US03 – Locais ([POST /api/places](http://localhost:3009/api-docs/#/Places/post_api_places))

| ID | Condição | Resultado Esperado | Camada |
|----|----------|-----------------|--------|
| 1 | Cadastro com nome e tipo | Local cadastrado com sucesso | API |
| 2 | Cadastro sem nome | Erro 400 - Nome obrigatório | API |
| 3 | Cadastro sem tipo | Erro 400 - Tipo obrigatório | API |

### US04 – Listagem de Locais ([GET /api/places](http://localhost:3009/api-docs/#/Places/get_api_places))

| ID | Condição | Resultado Esperado | Camada |
|----|----------|-----------------|--------|
| 1 | Listar todos os locais | Retornar lista de locais cadastrados | API |
| 2 | Aplicar filtro por tipo | Retornar lista filtrada corretamente | API |

### US05 e US06 – Favoritos ([POST/DELETE/GET /api/users/{id}/favorites](http://localhost:3009/api-docs/#/Favorites))

| ID | Condição | Resultado Esperado | Camada |
|----|----------|-----------------|--------|
| 1 | Adicionar local aos favoritos | Local adicionado à lista do usuário | API |
| 2 | Remover local dos favoritos | Local removido da lista do usuário | API |
| 3 | Listar favoritos | Retornar lista atualizada de favoritos | API |

### US07 e US08 – Avaliações ([POST/GET /api/places/{id}/reviews](http://localhost:3009/api-docs/#/Reviews))

| ID | Condição | Resultado Esperado | Camada |
|----|----------|-----------------|--------|
| 1 | Cadastrar avaliação válida | Avaliação registrada com sucesso | API |
| 2 | Cadastrar avaliação sem nota | Erro 400 - Nota obrigatória | API |
| 3 | Listar avaliações de um local | Retornar lista de avaliações corretamente | API |

---

## 4. Missões de Teste Exploratório
- Explorar cadastro e autenticação de usuários, verificando integridade dos dados e mensagens de erro.  
- Explorar cadastro de locais e listagem com filtros variados.  
- Explorar adição, remoção e listagem de favoritos, incluindo manipulação sem autenticação.  
- Explorar cadastro e listagem de avaliações, garantindo consistência de notas e comentários.  

---

## 5. Testes Não-Funcionais

| Tipo | Teste | Resultado Esperado |
|------|-------|-----------------|
| Performance | GET /api/places sob carga de 50 usuários virtuais no K6 | - http_req_duration p(90) < 3000 ms<br>- http_req_duration max < 5000 ms<br>- http_req_failed rate < 1% |
| Segurança | Acesso a rotas protegidas sem token | Erro 401 - Unauthorized |
| Segurança | Token inválido ou expirado | Erro 401 - Unauthorized |
| Confiabilidade | Cadastro simultâneo de usuários | Não criar duplicados, manter consistência |
| Usabilidade | Mensagens de erro | Mensagens claras e compreensíveis |

---

## 6. Automação de Testes

| ID | Condição | Resultado Esperado | Camada |
|----|----------|-----------------|--------|
| 1 | Cadastro de usuário válido | Usuário cadastrado com sucesso | API |
| 2 | Login válido | Token JWT retornado | API |
| 3 | Cadastro de local | Local cadastrado com sucesso | API |
| 4 | Listagem de locais | Lista de locais retornada | API |
| 5 | Adicionar favorito | Local adicionado com sucesso | API |
| 6 | Remover favorito | Local removido com sucesso | API |
| 7 | Cadastro de avaliação | Avaliação registrada com sucesso | API |
| 8 | Listagem de avaliações | Lista de avaliações retornada | API |

**Ferramentas:** Mocha, Chai, Supertest

---

## 7. Mapeamento dos Dados de Teste

| Dado | Tipo | Responsável | Status |
|------|------|-------------|--------|
| Usuário padrão (id: 1, nome: "Emanuele Fraga", email: manu.fraga@email.com, senha: 123456) | Dados em memória | Emanuele | Disponível |
| Local padrão (id: 1, name: "Dobby Center", type: "Shopping") | Dados em memória | Emanuele | Disponível |

📌 **Observação:**  
Os dados são criados apenas durante a execução dos testes automatizados via `mockData.js`. Para testes manuais (Postman), é necessário cadastrar usuários e locais via endpoints antes de utilizá-los.

---

## 8. Defeitos Conhecidos

| ID | Defeito | Camada |
|----|--------|--------|
| BUG-001 | API permite cadastrar usuário com e-mail já existente | API |
