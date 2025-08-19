📄 Documento de Requisitos Funcionais – Dobby Map
1. Objetivo

Facilitar que donos de pets encontrem, avaliem e favoritem locais pet-friendly.

2. Funcionalidades Principais
🔑 Usuários

Cadastro e login de usuários com nome, e-mail e senha.

Login com geração de token JWT.

Logout.

📍 Locais

Cadastro de locais pet-friendly com:

Nome, endereço, tipo (parque, shopping, restaurante, hotel, pet shop), descrição.

Listagem de locais cadastrados.

Filtros por tipo e por limite de resultados.

Ordenação por locais mais recentes ou mais avaliados.

⭐ Avaliações

Usuários autenticados podem avaliar locais com:

Nota (1 a 5)

Comentário opcional

Exibição da média de avaliações de cada local.

❤️ Favoritos

Usuários podem favoritar/desfavoritar locais.

Visualizar lista de locais favoritados.

🔍 Busca

Busca de locais por nome.

3. Regras de Negócio

Apenas usuários autenticados podem cadastrar locais, avaliar e favoritar.

E-mail deve ser único no cadastro de usuário.

Cada usuário só pode fazer uma avaliação por local (pode atualizar sua avaliação).

4. Requisitos Não Funcionais

O sistema deve responder em até 2 segundos em 95% das requisições.

Interface deve ser responsiva (desktop, tablet e mobile).

Dados devem ser armazenados em banco de dados relacional.

Senhas devem ser criptografadas.

Disponibilidade mínima: 99%.