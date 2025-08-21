# 📋 Requisitos Funcionais e Regras de Negócio - Dobby Map API

Este documento descreve os requisitos funcionais e as regras de negócio da Dobby Map API.

---

## ✅ Requisitos Funcionais

### 1. Cadastro de Usuário
- Deve ser verificado se o e-mail já foi cadastrado.
- Campos obrigatórios: nome, e-mail e senha.
- Retornar mensagem clara de sucesso/erro.
- Endpoint: `POST /api/users`

### 2. Listagem de Usuários
- O sistema deve permitir listar todos os usuários cadastrados.
- Endpoint: `GET /api/users`

### 3. Login de Usuário
- Campos obrigatórios: e-mail e senha.
- Retornar token JWT em caso de sucesso.
- Retornar erro de autenticação em caso de falha.
- Endpoint: `POST /api/auth/login`

### 4. Cadastro de Local
- Usuário autenticado pode cadastrar locais pet-friendly.
- Campos obrigatórios: nome e tipo.
- Retornar mensagem clara de sucesso/erro.
- Endpoint: `POST /api/places`

### 5. Listagem de Locais
- Deve listar todos os locais cadastrados no sistema.
- Permitir busca por filtros como tipo.
- Endpoint: `GET /api/places`

### 6. Buscar Local por ID
- Retornar dados completos do local solicitado.
- Endpoint: `GET /api/places/{id}`

### 7. Cadastrar Avaliação de Local
- Campos obrigatórios: nota (1 a 5) e comentário.
- Validar que a nota seja um número inteiro entre 1 e 5.
- Usuário não pode avaliar o mesmo local mais de uma vez.
- Endpoint: `POST /api/places/{id}/reviews`

### 8. Listar Avaliações de um Local
- Retornar todas as avaliações do local consultado.
- Endpoint: `GET /api/places/{id}/reviews`

### 9. Adicionar Local como Favorito
- Adicionar um local aos favoritos de um usuário.
- Autenticação obrigatória.
- Endpoint: `POST /api/users/{id}/favorites/{placeId}`

### 10. Remover Local dos Favoritos
- Remover um local previamente favoritado por um usuário.
- Autenticação obrigatória.
- Endpoint: `DELETE /api/users/{id}/favorites/{placeId}`

### 11. Listar Favoritos de um Usuário
- Retornar a lista de locais favoritos do usuário.
- Endpoint: `GET /api/users/{id}/favorites`

---

## 📌 Regras de Negócio

- **Usuário único:** Não permitir cadastro com e-mail já existente.
- **Autenticação obrigatória:** Para ações protegidas como cadastro de local, avaliação, favoritos.
- **Nota válida:** Somente notas de 1 a 5 devem ser aceitas.
- **Avaliação única por local:** Um mesmo usuário só pode avaliar um local uma vez.
- **Favoritos exclusivos por usuário:** Cada usuário gerencia seus próprios favoritos.

---

## 🔍 Observações

- Todas as mensagens de erro e sucesso devem ser claras e informativas.
- As respostas devem seguir padrão de status HTTP corretos (`201`, `400`, `401`, etc).
- Autenticação deve ser realizada com `Authorization: Bearer <token>` no header.
- Dados de usuários e locais são mantidos apenas em memória para testes locais.

---

## 🔄 Fluxo Básico

1. Usuário se cadastra → `POST /api/users`  
2. Usuário realiza login → `POST /api/auth/login`  
3. Usuário cadastra local → `POST /api/places`  
4. Usuário busca locais cadastrados → `GET /api/places`  
5. Usuário busca detalhes de um local → `GET /api/places/{id}`  
6. Usuário avalia local → `POST /api/places/{id}/reviews`  
7. Usuário busca avaliações de um local → `GET /api/places/{id}/reviews`  
8. Usuário adiciona local como favorito → `POST /api/users/{id}/favorites/{placeId}`  
9. Usuário lista seus locais favoritos → `GET /api/users/{id}/favorites`  

---

