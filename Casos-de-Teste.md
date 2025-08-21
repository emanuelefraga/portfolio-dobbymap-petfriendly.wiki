# 📑 Casos de Teste - Dobby Map API
Baseado na ISO-29119-3 e adaptado para testes de API.

---

## ✅ CT01 – Login com credenciais válidas
**Prioridade:** Alta  
**Rastreabilidade:** US01

**Pré-condições:**  
- Usuário cadastrado com e-mail e senha válidos.

**Requisição:**  
- `POST /auth/login` com `{ email, senha }` válidos.

**Resultado Esperado:**  
- Retornar Status `200` com token JWT válido.

**Pós-condições:**  
- O token JWT pode ser utilizado para acessar endpoints que exigem autenticação.

**Cenário BDD:**  
```gherkin
Dado que o usuário está cadastrado com e-mail e senha válidos
Quando envio a requisição POST /auth/login com o e-mail e senha deste usuário
Então a resposta deve retornar status 200
E o corpo da resposta deve conter um token JWT válido
```
## ✅ CT02 – Login com senha inválida

**Prioridade:** Baixa  
**Rastreabilidade:** US01  

### Pré-condições:
- Usuário cadastrado com e-mail e senha válidos.

### Requisição:
- `POST /auth/login` com senha incorreta.

### Resultado Esperado:
- Retornar Status `401 Unauthorized` com mensagem de erro.

### Cenário BDD:
```gherkin
Dado que o usuário está cadastrado com e-mail e senha válidos
Quando envio a requisição POST /auth/login com senha incorreta
Então a resposta deve retornar status 401
E o corpo da resposta deve conter uma mensagem de erro informando que as credenciais são inválidas
```

## ✅ CT03 – Login com usuário não cadastrado

**Prioridade:** Média  
**Rastreabilidade:** US01  

### Pré-condições:
- Nenhum usuário com o e-mail informado está cadastrado no sistema.

### Requisição:
- `POST /auth/login` com `{ email, senha }` de usuário inexistente.

### Resultado Esperado:
- Retornar Status `401 Unauthorized` com mensagem de erro.

### Pós-condições:
- Nenhum token é gerado.

### Cenário BDD:
```gherkin
Dado que não existe usuário cadastrado com o e-mail informado
Quando envio a requisição POST /auth/login com esse e-mail e uma senha qualquer
Então a resposta deve retornar status 401
E o corpo da resposta deve conter uma mensagem de erro indicando falha na autenticação
```

## ✅ CT04 – Login com dados incompletos

**Prioridade:** Alta  
**Rastreabilidade:** US01  

### Pré-condições:
- Nenhuma. O teste é feito com campos ausentes ou vazios.

### Requisição:
- `POST /auth/login` com `{ email }`, `{ senha }` ou ambos ausentes/inválidos.

### Resultado Esperado:
- Retornar Status `400 Bad Request` com mensagem de erro de validação.

### Pós-condições:
- Nenhum token é gerado e a autenticação é negada.

### Cenário BDD:
```gherkin
Dado que o usuário envia uma requisição incompleta de login
Quando envio a requisição POST /auth/login sem o campo de e-mail, senha ou ambos
Então a resposta deve retornar status 400
E o corpo da resposta deve conter uma mensagem indicando campos obrigatórios ausentes
```

## ✅ CT05 – Cadastrar usuário com e-mail já existente

**Prioridade:** Média  
**Rastreabilidade:** US02  

### Pré-condições:
- Um usuário com o e-mail informado já está cadastrado no sistema.

### Requisição:
- `POST /users` com `{ nome, email, senha }`, utilizando um e-mail já existente.

### Resultado Esperado:
- Retornar Status `400 Bad Request` com mensagem indicando que o e-mail já está cadastrado.

### Pós-condições:
- Nenhum novo usuário é criado.

### Cenário BDD:
```gherkin
Dado que já existe um usuário com o e-mail fornecido
Quando envio a requisição POST /users com o mesmo e-mail
Então a resposta deve retornar status 400
E o corpo da resposta deve conter uma mensagem informando que o e-mail já está cadastrado
```

## ✅ CT06 – Cadastrar usuário sem informar campos obrigatórios

**Prioridade:** Alta  
**Rastreabilidade:** US02  

### Pré-condições:
- Nenhuma. O teste é feito com campos ausentes ou vazios.

### Requisição:
- `POST /users` com `{ nome }`, `{ email }`, `{ senha }` ou todos ausentes/inválidos.

### Resultado Esperado:
- Retornar Status `400 Bad Request` com mensagem de erro de validação.

### Pós-condições:
- Nenhum usuário é criado.

### Cenário BDD:
```gherkin
Dado que o usuário tenta se cadastrar com dados incompletos
Quando envio a requisição POST /users sem informar nome, e-mail ou senha
Então a resposta deve retornar status 400
E o corpo da resposta deve conter uma mensagem indicando que os campos são obrigatórios
```
## ✅ CT07 – Listar usuários cadastrados

**Prioridade:** Média  
**Rastreabilidade:** US02  

### Pré-condições:
- Um ou mais usuários previamente cadastrados na base.

### Requisição:
- `GET /users` com token de autenticação válido.

### Resultado Esperado:
- Retornar Status `200 OK` com lista dos usuários cadastrados.

### Pós-condições:
- Nenhuma alteração no sistema.

### Cenário BDD:
```gherkin
Dado que existem usuários cadastrados no sistema
Quando envio a requisição GET /users com um token válido
Então a resposta deve retornar status 200
E o corpo da resposta deve conter a lista dos usuários cadastrados
```
## ✅ CT08 – Cadastrar local com sucesso

**Prioridade:** Alta  
**Rastreabilidade:** US03  

### Pré-condições:
- Usuário autenticado com token válido.

### Requisição:
- `POST /places` com dados válidos: `{ name, type }`.

### Resultado Esperado:
- Retornar Status `201 Created` com mensagem de sucesso e dados do local criado.

### Pós-condições:
- Novo local é salvo e pode ser consultado na listagem de locais.

### Cenário BDD:
```gherkin
Dado que o usuário está autenticado com um token válido
Quando envio a requisição POST /places com os campos name e type preenchidos corretamente
Então a resposta deve retornar status 201
E o corpo da resposta deve conter uma mensagem de sucesso e os dados do local cadastrado
```
## ✅ CT09 – Cadastrar local com campos obrigatórios vazios

**Prioridade:** Média  
**Rastreabilidade:** US03  

### Pré-condições:
- Usuário autenticado com token válido.

### Requisição:
- `POST /places` com campos `{ name }`, `{ type }` ou ambos ausentes/vazios.

### Resultado Esperado:
- Retornar Status `400 Bad Request` com mensagem de erro de validação indicando campos obrigatórios.

### Pós-condições:
- Nenhum local é criado e a requisição é rejeitada.

### Cenário BDD:
```gherkin
Dado que o usuário está autenticado com um token válido
Quando envio a requisição POST /places com o campo name ou type vazio ou ausente
Então a resposta deve retornar status 400
E o corpo da resposta deve conter uma mensagem informando que os campos obrigatórios não foram preenchidos
```
## ✅ CT10 – Listar todos os locais cadastrados

**Prioridade:** Alta  
**Rastreabilidade:** US04  

### Pré-condições:
- O sistema possui locais previamente cadastrados.

### Requisição:
- `GET /places` com ou sem parâmetros de filtro.

### Resultado Esperado:
- Retornar Status `200 OK` com uma lista de locais cadastrados no sistema.

### Pós-condições:
- A lista deve incluir todos os locais existentes de forma completa e paginada (se aplicável).

### Cenário BDD:
```gherkin
Dado que existem locais cadastrados no sistema
Quando envio a requisição GET /places
Então a resposta deve retornar status 200
E o corpo da resposta deve conter a lista de locais cadastrados
```
## ✅ CT11 – Listar locais filtrando por tipo

**Prioridade:** Alta  
**Rastreabilidade:** US04  

### Pré-condições:
- Existem locais cadastrados no sistema com diferentes tipos (ex: parque, shopping, restaurante, etc).

### Requisição:
- `GET /places?type=shopping` (ou outro tipo válido).

### Resultado Esperado:
- Retornar Status `200 OK` com a lista de locais do tipo especificado.

### Pós-condições:
- A resposta inclui apenas locais do tipo correspondente ao filtro informado.

### Cenário BDD:
```gherkin
Dado que existem locais cadastrados de diferentes tipos
Quando envio a requisição GET /places com o parâmetro type=shopping
Então a resposta deve retornar status 200
E o corpo da resposta deve conter apenas os locais do tipo "shopping"
```
## ✅ CT12 – Cadastrar local com dados válidos

**Prioridade:** Alta  
**Rastreabilidade:** US03  

### Pré-condições:
- Usuário autenticado com token JWT válido.

### Requisição:
- `POST /places` com os campos válidos `{ name, type }`.

### Resultado Esperado:
- Retornar Status `201 Created` com mensagem de sucesso e dados do local cadastrado.

### Pós-condições:
- O novo local fica disponível na listagem geral e pode ser favoritado ou avaliado.

### Cenário BDD:
```gherkin
Dado que o usuário está autenticado com token válido
Quando envio a requisição POST /places com os campos "name" e "type" preenchidos corretamente
Então a resposta deve retornar status 201
E o corpo da resposta deve conter os dados do local cadastrado com sucesso
```
## ✅ CT13 – Cadastrar local com nome ausente

**Prioridade:** Média  
**Rastreabilidade:** US03  

### Pré-condições:
- Usuário autenticado com token JWT válido.

### Requisição:
- `POST /places` com o campo `type` preenchido, mas sem o campo `name`.

### Resultado Esperado:
- Retornar Status `400 Bad Request` com mensagem de erro indicando que o nome é obrigatório.

### Pós-condições:
- O local não é cadastrado no sistema.

### Cenário BDD:
```gherkin
Dado que o usuário está autenticado com token válido
Quando envio a requisição POST /places com o campo "name" ausente
Então a resposta deve retornar status 400
E o corpo da resposta deve conter uma mensagem de erro indicando que o nome é obrigatório
```
## ✅ CT14 – Cadastrar local com tipo ausente

**Prioridade:** Média  
**Rastreabilidade:** US03  

### Pré-condições:
- Usuário autenticado com token JWT válido.

### Requisição:
- `POST /places` com o campo `name` preenchido, mas sem o campo `type`.

### Resultado Esperado:
- Retornar Status `400 Bad Request` com mensagem de erro indicando que o tipo é obrigatório.

### Pós-condições:
- O local não é cadastrado no sistema.

### Cenário BDD:
```gherkin
Dado que o usuário está autenticado com token válido
Quando envio a requisição POST /places com o campo "type" ausente
Então a resposta deve retornar status 400
E o corpo da resposta deve conter uma mensagem de erro indicando que o tipo é obrigatório
```
## ✅ CT15 – Listar locais

**Prioridade:** Alta  
**Rastreabilidade:** US04  

### Pré-condições:
- Deve haver locais cadastrados no sistema.

### Requisição:
- `GET /places`

### Resultado Esperado:
- Retornar Status `200 OK` com a lista de locais cadastrados.

### Pós-condições:
- Nenhuma alteração no sistema.

### Cenário BDD:
```gherkin
Dado que existem locais cadastrados no sistema
Quando envio a requisição GET /places
Então a resposta deve retornar status 200
E o corpo da resposta deve conter a lista de locais cadastrados
```
## ✅ CT16 – Filtrar locais por tipo

**Prioridade:** Média  
**Rastreabilidade:** US04  

### Pré-condições:
- Deve haver locais cadastrados de diferentes tipos (ex: “Praia”, “Shopping”, “Restaurante”).

### Requisição:
- `GET /places?type=Praia`

### Resultado Esperado:
- Retornar Status `200 OK` com a lista de locais filtrada por tipo.

### Pós-condições:
- Nenhuma alteração no sistema.

### Cenário BDD:
```gherkin
Dado que existem locais cadastrados com diferentes tipos
Quando envio a requisição GET /places com o parâmetro type igual a "Praia"
Então a resposta deve retornar status 200
E o corpo da resposta deve conter somente os locais do tipo "Praia"
```
## ✅ CT17 – Adicionar local aos favoritos

**Prioridade:** Alta  
**Rastreabilidade:** US05  

### Pré-condições:
- Usuário autenticado.
- Local válido previamente cadastrado.

### Requisição:
- `POST /users/{id}/favorites/{placeId}`

### Resultado Esperado:
- Retornar Status `200 OK` com mensagem de sucesso e confirmação de adição.

### Pós-condições:
- O local é adicionado à lista de favoritos do usuário.

### Cenário BDD:
```gherkin
Dado que o usuário está autenticado
E existe um local cadastrado com um id válido
Quando envio a requisição POST /users/{id}/favorites/{placeId}
Então a resposta deve retornar status 200
E o corpo da resposta deve confirmar que o local foi adicionado aos favoritos
```
## ✅ CT18 – Remover local dos favoritos

**Prioridade:** Alta  
**Rastreabilidade:** US05  

### Pré-condições:
- Usuário autenticado.
- Local previamente adicionado aos favoritos do usuário.

### Requisição:
- `DELETE /users/{id}/favorites/{placeId}`

### Resultado Esperado:
- Retornar Status `200 OK` com mensagem de sucesso e confirmação de remoção.

### Pós-condições:
- O local é removido da lista de favoritos do usuário.

### Cenário BDD:
```gherkin
Dado que o usuário está autenticado
E possui um local previamente adicionado aos favoritos
Quando envio a requisição DELETE /users/{id}/favorites/{placeId}
Então a resposta deve retornar status 200
E o corpo da resposta deve confirmar que o local foi removido dos favoritos
```
## ✅ CT19 – Listar locais cadastrados

**Prioridade:** Alta  
**Rastreabilidade:** US06  

### Pré-condições:
- Usuário autenticado.
- Existência de locais cadastrados na base de dados.

### Requisição:
- `GET /places`

### Resultado Esperado:
- Retornar Status `200 OK` com a lista completa dos locais cadastrados.

### Pós-condições:
- Nenhuma alteração nos dados; apenas leitura.

### Cenário BDD:
```gherkin
Dado que existem locais cadastrados no sistema
E o usuário está autenticado
Quando envio a requisição GET /places
Então a resposta deve retornar status 200
E o corpo da resposta deve conter a lista de locais cadastrados
```
## ✅ CT20 – Filtrar locais por tipo

**Prioridade:** Média  
**Rastreabilidade:** US06  

### Pré-condições:
- Existência de locais cadastrados com diferentes tipos (ex: "Shopping", "Parque").
- Usuário autenticado.

### Requisição:
- `GET /places?type=Shopping`

### Resultado Esperado:
- Retornar Status `200 OK` com lista apenas dos locais com o tipo informado.

### Pós-condições:
- Nenhuma alteração nos dados; apenas leitura.

### Cenário BDD:
```gherkin
Dado que existem locais cadastrados de diferentes tipos
E o usuário está autenticado
Quando envio a requisição GET /places com o parâmetro type igual a "Shopping"
Então a resposta deve retornar status 200
E o corpo da resposta deve conter apenas os locais com tipo "Shopping"
```
## ✅ CT21 – Cadastrar avaliação válida

**Prioridade:** Alta  
**Rastreabilidade:** US07  

### Pré-condições:
- Usuário autenticado.
- Local existente no sistema.

### Requisição:
- `POST /places/{id}/reviews` com campos válidos como `{ rating: 5, comment: "Ótimo local!" }`

### Resultado Esperado:
- Retornar Status `201 Created` com os dados da avaliação criada.

### Pós-condições:
- A avaliação é salva e vinculada ao local correspondente.

### Cenário BDD:
```gherkin
Dado que o usuário está autenticado
E existe um local válido no sistema
Quando envio a requisição POST /places/{id}/reviews com nota e comentário válidos
Então a resposta deve retornar status 201
E o corpo da resposta deve conter os dados da avaliação criada
```
## ✅ CT22 – Cadastrar avaliação sem nota

**Prioridade:** Alta  
**Rastreabilidade:** US07  

### Pré-condições:
- Usuário autenticado.
- Local válido existente no sistema.

### Requisição:
- `POST /places/{id}/reviews` com `{ comment: "Muito bom atendimento" }`, mas sem o campo `rating`.

### Resultado Esperado:
- Retornar Status `400 Bad Request` com mensagem de erro indicando que a nota é obrigatória.

### Pós-condições:
- A avaliação não é salva e nenhuma alteração é feita no banco de dados.

### Cenário BDD:
```gherkin
Dado que o usuário está autenticado
E existe um local válido no sistema
Quando envio a requisição POST /places/{id}/reviews sem o campo rating
Então a resposta deve retornar status 400
E o corpo da resposta deve conter uma mensagem informando que a nota é obrigatória
```
## ✅ CT23 – Cadastrar avaliação duplicada pelo mesmo usuário

**Prioridade:** Alta  
**Rastreabilidade:** US07  

### Pré-condições:
- Usuário autenticado.
- Local válido existente no sistema.
- O usuário já cadastrou uma avaliação anteriormente para o local.

### Requisição:
- `POST /places/{id}/reviews` com nova avaliação para o mesmo local.

### Resultado Esperado:
- Retornar Status `400 Bad Request` com mensagem indicando que o usuário já avaliou o local.

### Pós-condições:
- A nova avaliação não é salva e os dados existentes permanecem inalterados.

### Cenário BDD:
```gherkin
Dado que o usuário está autenticado
E já existe uma avaliação feita por ele para o mesmo local
Quando envio a requisição POST /places/{id}/reviews novamente
Então a resposta deve retornar status 400
E o corpo da resposta deve conter uma mensagem informando que o usuário já avaliou esse local
```
## ✅ CT24 – Listar avaliações de um local com sucesso

**Prioridade:** Alta  
**Rastreabilidade:** US08  

### Pré-condições:
- Local válido existente com pelo menos uma avaliação cadastrada.

### Requisição:
- `GET /places/{id}/reviews` com o ID do local.

### Resultado Esperado:
- Retornar Status `200 OK` com lista de avaliações associadas ao local.

### Pós-condições:
- Nenhuma alteração no sistema. Apenas consulta realizada.

### Cenário BDD:
```gherkin
Dado que o local possui avaliações cadastradas
Quando envio a requisição GET /places/{id}/reviews com um ID de local válido
Então a resposta deve retornar status 200
E o corpo da resposta deve conter a lista de avaliações desse local
```
## ✅ CT25 – Listar avaliações de local inexistente

**Prioridade:** Média  
**Rastreabilidade:** US08  

### Pré-condições:
- ID de local inexistente (não cadastrado na base de dados).

### Requisição:
- `GET /places/{id}/reviews` com um ID inválido ou inexistente.

### Resultado Esperado:
- Retornar Status `404 Not Found` com mensagem informando que o local não foi encontrado.

### Pós-condições:
- Nenhuma. Apenas tentativa de consulta inválida.

### Cenário BDD:
```gherkin
Dado que envio uma requisição com ID de local inexistente
Quando envio a requisição GET /places/{id}/reviews
Então a resposta deve retornar status 404
E o corpo da resposta deve conter uma mensagem informando que o local não foi encontrado
```
## ✅ CT26 – Cadastrar avaliação com nota inválida

**Prioridade:** Alta  
**Rastreabilidade:** US07  

### Pré-condições:
- Usuário autenticado.
- Local válido já cadastrado.

### Requisição:
- `POST /places/{id}/reviews` com nota fora do intervalo permitido (ex: -1, 6 ou texto).

### Resultado Esperado:
- Retornar Status `400 Bad Request` com mensagem de erro de validação.

### Pós-condições:
- Nenhuma avaliação é criada.

### Cenário BDD:
```gherkin
Dado que o usuário está autenticado
E o local já está cadastrado
Quando envio a requisição POST /places/{id}/reviews com uma nota inválida
Então a resposta deve retornar status 400
E o corpo da resposta deve conter uma mensagem de erro indicando que a nota é inválida
```
## ✅ CT27 – Listar avaliações de um local

**Prioridade:** Alta  
**Rastreabilidade:** US08  

### Pré-condições:
- Local já cadastrado com uma ou mais avaliações.

### Requisição:
- `GET /places/{id}/reviews`

### Resultado Esperado:
- Retornar Status `200 OK` com a lista de avaliações existentes para o local.

### Pós-condições:
- Nenhuma alteração no sistema; apenas leitura de dados.

### Cenário BDD:
```gherkin
Dado que existe um local com avaliações cadastradas
Quando envio a requisição GET /places/{id}/reviews
Então a resposta deve retornar status 200
E o corpo da resposta deve conter a lista de avaliações do local
```
## ✅ CT28 – Tentar cadastrar avaliação sem nota

**Prioridade:** Alta  
**Rastreabilidade:** US07  

### Pré-condições:
- Usuário autenticado
- Local já cadastrado

### Requisição:
- `POST /places/{id}/reviews` com ausência do campo `rating`

### Resultado Esperado:
- Retornar Status `400 Bad Request` com mensagem indicando que a nota é obrigatória.

### Pós-condições:
- Nenhuma avaliação é registrada.

### Cenário BDD:
```gherkin
Dado que o usuário está autenticado e deseja avaliar um local
Quando envio a requisição POST /places/{id}/reviews sem informar a nota
Então a resposta deve retornar status 400
E o corpo da resposta deve conter uma mensagem indicando que a nota é obrigatória
```
## ✅ CT29 – Listar avaliações de um local com sucesso

**Prioridade:** Alta  
**Rastreabilidade:** US08  

### Pré-condições:
- Avaliações previamente registradas para um local específico

### Requisição:
- `GET /places/{id}/reviews`

### Resultado Esperado:
- Retornar Status `200 OK` com uma lista de avaliações associadas ao local.

### Pós-condições:
- Nenhuma alteração de estado no sistema.

### Cenário BDD:
```gherkin
Dado que existem avaliações cadastradas para um local
Quando envio a requisição GET /places/{id}/reviews
Então a resposta deve retornar status 200
E o corpo da resposta deve conter a lista de avaliações do local
```

---

## 📌 Observações Finais

- Todos os testes foram planejados com base nos requisitos funcionais da Dobby Map API, cobrindo as principais operações de autenticação, gerenciamento de usuários, locais, favoritos e avaliações.
- Os testes automatizados foram implementados com Mocha, Chai e Supertest, e os testes de performance com K6.
- Casos de teste foram escritos seguindo a ISO-29119-3, utilizando formato Gherkin para maior clareza e rastreabilidade.
- Dados mockados são carregados apenas em ambiente de teste e não persistem em banco de produção.
- Eventuais **bugs identificados** estão documentados na seção de Issue e serão monitorados até resolução.
- Estes casos de teste poderão ser expandidos conforme novas features forem implementadas ou regras de negócio alteradas.

---

## 📎 Versão do Documento

- Versão: `1.0`
- Última atualização: `20/08/2025`
- Responsável: Emanuele Fraga

