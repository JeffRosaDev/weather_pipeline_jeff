# 🌦️ Weather Data Pipeline

Pipeline ETL desenvolvido para coletar, transformar e armazenar dados meteorológicos utilizando Python, Apache Airflow, PostgreSQL e Docker.

Este projeto foi construído como prática de Engenharia de Dados, seguindo como referência o projeto da Luiza Vieira e adaptado para fins de estudo e aprendizado.

---

# 📌 Objetivo

Automatizar a coleta de dados meteorológicos através da API OpenWeather, realizar transformações nos dados e armazená-los em um banco PostgreSQL para futuras análises.

Todo o processo é orquestrado pelo Apache Airflow e executado em containers Docker.

---

# 🏗️ Arquitetura

```text
OpenWeather API
       │
       ▼
  Extract (Python)
       │
       ▼
 Transform (Pandas)
       │
       ▼
 Load (PostgreSQL)
       │
       ▼
 Apache Airflow
       │
       ▼
 Docker
```

## Arquitetura

```md
## Arquitetura

![Arquitetura do Projeto](arquitetura_de_dados_draw.png)
---

# 🚀 Tecnologias Utilizadas

- Python 3.12
- Apache Airflow
- PostgreSQL
- Docker
- Docker Compose
- Pandas
- Requests
- SQLAlchemy
- dotenv

---

# 📂 Estrutura do Projeto

```text
weather_pipeline_jeff/
│
├── airflow/
│   ├── dags/
│   │   └── weather_dag.py
│   │
│   └── logs/
│
├── src/
│   ├── extract_data.py
│   ├── transform_data.py
│   └── load_data.py
│
├── .env
├── docker-compose.yaml
├── requirements.txt
└── README.md
```

---

# ⚙️ Como Funciona

O pipeline segue o modelo ETL:

## 1. Extract

Realiza uma requisição para a API OpenWeather e coleta:

- Temperatura
- Umidade
- Pressão atmosférica
- Velocidade do vento
- Descrição climática
- Data e horário da coleta

## 2. Transform

Os dados são tratados utilizando Pandas:

- Conversão de formatos
- Organização das colunas
- Padronização dos dados
- Limpeza de informações desnecessárias

## 3. Load

Os dados transformados são inseridos automaticamente em uma tabela PostgreSQL.

---

# 🔄 Orquestração com Airflow

O Apache Airflow é responsável por:

- Executar o pipeline automaticamente
- Controlar dependências entre tarefas
- Monitorar execuções
- Registrar logs
- Identificar falhas

Fluxo da DAG:

```text
extract
   ↓
transform
   ↓
load
```

---

# 🐳 Execução com Docker

O ambiente completo roda através de containers Docker.

Serviços:

- PostgreSQL
- Apache Airflow Webserver
- Apache Airflow Scheduler

---

# 📥 Instalação

## Clonar repositório

```bash
git clone https://github.com/0Jeffo/weather_pipeline_jeff.git
cd weather_pipeline_jeff
```

## Criar arquivo .env

```env
API_KEY=sua_chave_openweather

POSTGRES_USER=airflow
POSTGRES_PASSWORD=airflow
POSTGRES_DB=weather_db
POSTGRES_HOST=postgres
POSTGRES_PORT=5432
```

## Subir containers

```bash
docker compose up -d
```

---

# 🌐 Acessando o Airflow

Após iniciar os containers:

```text
http://localhost:8080
```

Credenciais padrão:

```text
Usuário: airflow
Senha: airflow
```

---

# 📊 Exemplo de Dados Armazenados

| Data | Cidade | Temperatura | Umidade |
|--------|---------|------------|----------|
| 2025-06-10 | Recife | 28°C | 75% |
| 2025-06-10 | Recife | 29°C | 73% |

---

# 🎯 Aprendizados

Durante o desenvolvimento deste projeto foram praticados conceitos de:

- Engenharia de Dados
- ETL
- Consumo de APIs REST
- Manipulação de dados com Pandas
- Containers Docker
- Orquestração com Airflow
- Banco de Dados PostgreSQL
- Variáveis de ambiente
- Estruturação de projetos Python

---

# 🔮 Melhorias Futuras

- Dashboard com Power BI
- Dashboard com Streamlit
- Armazenamento em Data Lake
- Integração com AWS S3
- Testes automatizados
- Monitoramento e alertas
- CI/CD com GitHub Actions

---

# 📚 Referência

Projeto base utilizado para estudo:

- Luiza Vieira (vbluuiza)
- Pipeline ETL Weather Data Tutorial

O objetivo deste repositório é exclusivamente educacional, servindo como prática dos conceitos de Engenharia de Dados.

---

# 👨‍💻 Autor

Jeff Souza

GitHub:
https://github.com/0Jeffo

LinkedIn:
(adicione seu LinkedIn aqui)

---

Update README with project documentation
