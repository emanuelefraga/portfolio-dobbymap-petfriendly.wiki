# 📋 Requisitos Funcionais e Regras de Negócio - DobbyMap API

Este documento descreve os requisitos funcionais e as regras de negócio da DobbyMap API, que permite a busca, avaliação e marcação de favoritos de locais pet-friendly.

---

## ✅ Endpoints Principais

| Recurso / Funcionalidade          | Método | Endpoint                                  | Autenticação | Campos Obrigatórios                     | Descrição |
|---------------------------------|--------|------------------------------------------|--------------|----------------------------------------|-----------|
| Cadastro de Usuário              | POST   | /api/users                               | Não          | name, email, password, pet (name, type, breed) | Cria um novo usuário |
| Listagem de Usuários             | GET    | /api/users                               | Não          | -                                      | Lista todos os usuários |
| Busca de Usuário por ID          | GET    | /api/users/{id}                          | Não          | id                                     | Busca um usuário pelo ID |
| Login / Autenticação             | POST   | /api/auth/login                           | Não          | email, password                        | Autentica o usuário e retorna token JWT |
| Cadastro de Local                | POST   | /api/places                              | Sim          | name, type                              | Cria um novo local pet-friendly |
| Listagem de Locais               | GET    | /api/places                              | Não          | type (opcional), limit (opcional)      | Lista todos os locais com filtros |
| Busca de Local por ID            | GET    | /api/places/{id}                         | Não          | id                                     | Busca um local específico pelo ID |
| Cadastro de Avaliação de Local   | POST   | /api/places/{id}/reviews                 | Sim          | rating, comment                         | Cria uma avaliação para um local |
| Listagem de Avaliações de Local  | GET    | /api/places/{id}/reviews                 | Não          | id                                     | Lista todas as avaliações de um local |
| Listar Favoritos                 | GET    | /api/users/{id}/favorites                | Sim          | id                                     | Lista os favoritos de um usuário |
| Adicionar Favorito               | POST   | /api/users/{id}/favorites/{placeId}     | Sim          | id, placeId                             | Adiciona um local aos favoritos do usuário |
| Remover Favorito                 | DELETE | /api/users/{id}/favorites/{placeId}     | Sim          | id, placeId                             | Remove um local dos favoritos do usuário |

---

## 📌 Regras de Negócio

- **Usuário único:** não cadastrar usuários com e-mail já existente.  
- **Autenticação obrigatória:** apenas usuários logados podem cadastrar locais, avaliações ou gerenciar favoritos.  
- **Exclusividade de favoritos:** não é permitido adicionar um local já favoritado.  
- **Permissões:** usuários só podem gerenciar seus próprios favoritos.  
- **Avaliações:** nota deve estar entre 1 e 5.  

---

## 🔍 Observações

- Todas as mensagens de sucesso ou erro devem ser claras e detalhadas.  
- Não inclui chat, reserva de serviços ou geolocalização avançada (somente listagem e filtros).  

---

## 🔄 Fluxo Básico

1. Usuário se cadastra → `POST /api/users`  
2. Usuário realiza login → `POST /api/auth/login`  
3. Usuário cadastra local → `POST /api/places`  
4. Outro usuário visualiza locais → `GET /api/places`  
5. Usuário faz avaliação → `POST /api/places/{id}/reviews`  
6. Usuário adiciona local aos favoritos → `POST /api/users/{id}/favorites/{placeId}`  
7. Usuário remove local dos favoritos → `DELETE /api/users/{id}/favorites/{placeId}`
