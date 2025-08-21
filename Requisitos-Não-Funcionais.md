# 🚀 Requisitos Não Funcionais de Performance - Dobby Map API

Este documento descreve os requisitos não funcionais de performance da Dobby Map API, definindo critérios mínimos de desempenho que a API deve atender sob condições de carga simulada.  
Os testes devem ser realizados utilizando a ferramenta **K6**, permitindo o monitoramento de métricas como tempo de resposta, taxa de falha, throughput e comportamento sob usuários virtuais simultâneos.

---

## 1. Desempenho / Tempo de Resposta

- **90% das requisições** (`http_req_duration p(90)`) devem ser atendidas em **menos de 3 segundos**.
- Nenhuma requisição deve ultrapassar **5 segundos** (`http_req_duration max < 5000ms`).
- O tempo **médio de resposta** (`http_req_duration avg`) deve ser monitorado para detectar possíveis regressões.

---

## 2. Confiabilidade / Taxa de Falha

- A **taxa de falha** de requisições (`http_req_failed rate`) deve ser **menor que 1%**.
- Todas as respostas HTTP devem retornar **códigos válidos** (`200`, `201`).  
Erros como `4xx` ou `5xx` devem ser contabilizados na taxa de falha.

---

## 3. Capacidade / Escalabilidade

- A API deve suportar **picos de usuários simultâneos (VUs)** sem degradação significativa.
- O **throughput** (`http_reqs`) deve ser monitorado para garantir que a API suporte a demanda esperada.
- Os testes de carga devem incluir estágios com **rampa de usuários**, pico sustentado e queda.

---

## 4. Estabilidade / Iterações

- A **duração média de cada iteração** (`iteration_duration`) deve ser monitorada para identificar gargalos ou lentidão no fluxo completo.
- A estabilidade da API deve ser mantida mesmo com **repetições contínuas** durante o teste.

---

## 5. Monitoramento e Alertas

- Todas as métricas devem ser registradas via console ou saída JSON.
- Assegurar que logs de falha, latência e volume estejam acessíveis ao final dos testes.
- Regressões de performance devem acionar **alertas visuais no relatório K6**.

---

## 6. Thresholds Resumidos

| Métrica                 | Critério de Aceitação         |
|-------------------------|-------------------------------|
| `http_req_duration p(90)` | < 3 segundos                  |
| `http_req_duration max`  | < 5 segundos                  |
| `http_req_failed rate`   | < 1%                          |

---

## 📌 Observações

- Atualmente, os testes de performance foram executados no endpoint `GET /api/places` com 50 usuários virtuais (VUs).
- Os requisitos listados **são aplicáveis a todos os endpoints da API**.
- Os demais testes ainda precisam ser realizados e validados para endpoints como:  
  - `POST /api/users`  
  - `POST /api/auth/login`  
  - `POST /api/places/{id}/reviews`  
  - `GET /api/users/{id}/favorites`  
  - Entre outros.
