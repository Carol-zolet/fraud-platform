# Fraud Platform

Detecção de fraude em transações financeiras em tempo real: microsserviços orientados a eventos (Kafka), modelo XGBoost servido via FastAPI, autenticação JWT e auditoria imutável em PostgreSQL.

**Stack:** NestJS · FastAPI · Kafka · XGBoost · PostgreSQL · Docker Compose · Prometheus/Grafana · MLflow · GitHub Actions

**O que ele faz:** uma transação entra pelo API Gateway (JWT), é publicada no Kafka, o `ml-serving` calcula o score de fraude e o `audit-service` grava o resultado. Fluxo completo testado de ponta a ponta.

**Resultado do modelo:** <!-- PREENCHA: dataset (Credit Card Fraud, Kaggle), precision, recall, AUC-PR -->

---

## Arquitetura

```
Cliente ──▶ API Gateway (NestJS :3000) ──▶ Auth Service (NestJS :3002)
                    │ publica
                    ▼
            Kafka: transactions.raw
                    │ consome
                    ▼
            ML Serving (FastAPI :8000, XGBoost + Scaler)
                    │ publica
                    ▼
            Kafka: transactions.predictions
                    │ consome
                    ▼
            Audit Service (NestJS :3003) ──▶ PostgreSQL (audit_logs)
```

Infraestrutura de apoio: PostgreSQL, MongoDB, Redis, Zookeeper, MLflow, Prometheus, Grafana e Kafka UI, todos via `docker-compose.yml`.
Tópicos: `transactions.raw`, `transactions.features`, `transactions.predictions`, `transactions.dead-letter`.

| Serviço | Tecnologia | Porta | Função |
|---|---|---|---|
| api-gateway | NestJS | 3000 | Recebe transações, valida JWT, publica no Kafka |
| auth-service | NestJS | 3002 | Login (bcrypt) e emissão de JWT |
| audit-service | NestJS | 3003 | Consome predições, persiste e expõe consultas |
| ml-serving | FastAPI | 8000 | Predição de fraude (HTTP e Kafka) |

## Como rodar

Pré-requisitos: Docker e Docker Compose, ~10 GB livres e as portas 3000, 3001, 3002, 3003, 5433, 6379, 8000, 8080, 9090, 27017 e 29092 livres.

```bash
cp .env.example .env      # ajuste os valores; nunca commite o .env real
docker compose up --build -d
docker compose ps         # kafka-setup sai com Exited (0): é o esperado
```

Atalhos: `make up`, `make down`, `make logs`, `make ps`.

### Testando o fluxo

```bash
# 1. Login
curl -s -X POST http://localhost:3002/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"<senha-de-teste-do-.env>"}'

# 2. Enviar transação
curl -s -X POST http://localhost:3000/transactions \
  -H "Content-Type: application/json" -H "Authorization: Bearer $TOKEN" \
  -d '{"amount": 15000, "merchant": "Loja Teste", "location": "Porto Alegre"}'

# 3. Conferir a predição
curl -s http://localhost:3003/audit/stats
curl -s "http://localhost:3003/audit?limit=5"
```

## Segurança

| Controle | Estado |
|---|---|
| Autenticação JWT entre gateway e auth-service | Implementado (HS256, segredo via `.env`) |
| Hash de senha | bcrypt |
| Segredos fora do código | `.env` ignorado pelo git; `.env.example` sem valores reais |
| Usuários de teste | Em memória, **somente para desenvolvimento** |
| Migração para RS256 | Planejada |
| Proteção da branch `main` e secret scanning | Planejado |

## Status e roadmap

**Funcionando (testado ponta a ponta):** gateway, auth, audit, ml-serving, stack de 14 serviços no Compose, pipeline de eventos no Kafka.

**Próximos passos:**
- [ ] Feature Service com Redis (cálculo de features em tempo real)
- [ ] Explicabilidade com SHAP no `ml-serving`
- [ ] Usuários persistidos e JWT em RS256
- [ ] Integrar ou separar as trilhas `aws-free/` (Lambda + Cognito + DynamoDB) e GKE (`terraform/`, `k8s/`)
- [ ] Validar o CI/CD (`.github/workflows/deploy.yml`)
- [ ] MongoDB e Redis ainda sobem, mas nenhum serviço grava neles

## Estrutura

```
api-gateway/  auth-service/  audit-service/   # NestJS
ml-serving/                                   # FastAPI + modelos
docker/                                       # init.sql, Prometheus, Grafana
notebooks/                                    # EDA e treino
k8s/  terraform/  aws-free/                   # trilhas de deploy alternativas
```

> Dataset: [Credit Card Fraud Detection (Kaggle)](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud). Baixe em `notebooks/data/`, ele não é versionado.
