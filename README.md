# 🌦️ Weather Data Pipeline

Pipeline ETL desenvolvido para coletar, transformar e armazenar dados meteorológicos utilizando Python, Apache Airflow, PostgreSQL e Docker.

Este projeto foi construído como prática de Engenharia de Dados, seguindo como referência o projeto da Luiza Vieira e adaptado para fins de estudo e aprendizado.

---

# 📌 Objetivo

Automatizar a coleta de dados meteorológicos através da API OpenWeather, realizar transformações nos dados e armazená-los em um banco PostgreSQL para futuras análises.

Todo o processo é orquestrado pelo Apache Airflow e executado em containers Docker.

---

# 🏗️ Arquitetura

## Fluxo do Pipeline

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

## Diagrama da Arquitetura

<p align="center">
  <img src="arquitetura_de_dados_draw.png" alt="Arquitetura do Projeto" width="900">
</p>

---

# 🚀 Tecnologias Utilizadas

* Python 3.12
* Apache Airflow
* PostgreSQL
* Docker
* Docker Compose
* Pandas
* Requests
* SQLAlchemy
* python-dotenv

---

# 📂 Estrutura do Projeto

```text
weather_pipeline_jeff/
│
├── dags/
│   └── weather_pipeline.py
│
├── notebooks/
│
├── src/
│   ├── extract.py
│   ├── transform.py
│   └── load.py
│
├── .gitignore
├── README.md
├── arquitetura_de_dados_draw.png
├── docker-compose.yaml
├── pyproject.toml
└── uv.lock
```

---

# ⚙️ Como Funciona

O pipeline segue o modelo ETL:

## 1️⃣ Extract

Realiza uma requisição para a API OpenWeather e coleta informações como:

* Temperatura
* Umidade
* Pressão atmosférica
* Velocidade do vento
* Descrição climática
* Data e horário da coleta

## 2️⃣ Transform

Os dados são tratados utilizando Pandas:

* Conversão de formatos
* Organização das colunas
* Padronização dos dados
* Limpeza de informações desnecessárias

## 3️⃣ Load

Os dados transformados são inseridos automaticamente em uma tabela PostgreSQL para armazenamento e análise futura.

---

# 🔄 Orquestração com Airflow

O Apache Airflow é responsável por:

* Executar o pipeline automaticamente
* Controlar dependências entre tarefas
* Monitorar execuções
* Registrar logs
* Identificar falhas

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

Todo o ambiente é executado através de containers Docker.

Serviços disponíveis:

* PostgreSQL
* Apache Airflow Webserver
* Apache Airflow Scheduler

---

# 📥 Instalação

## 1. Clonar o repositório

```bash
git clone https://github.com/0Jeffo/weather_pipeline_jeff.git
cd weather_pipeline_jeff
```

## 2. Criar arquivo .env

```env
API_KEY=sua_chave_openweather

POSTGRES_USER=airflow
POSTGRES_PASSWORD=airflow
POSTGRES_DB=weather_db
POSTGRES_HOST=postgres
POSTGRES_PORT=5432
```

## 3. Subir os containers

```bash
docker compose up -d
```

## 4. Verificar os containers

```bash
docker ps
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

| Data       | Cidade | Temperatura | Umidade |
| ---------- | ------ | ----------- | ------- |
| 2025-06-10 | Recife | 28°C        | 75%     |
| 2025-06-10 | Recife | 29°C        | 73%     |

---

# 🎯 Aprendizados

Durante o desenvolvimento deste projeto foram praticados conceitos de:

* Engenharia de Dados
* ETL
* Consumo de APIs REST
* Manipulação de dados com Pandas
* Containers Docker
* Orquestração com Apache Airflow
* Banco de Dados PostgreSQL
* Variáveis de ambiente
* Estruturação de projetos Python

---

# 🔮 Melhorias Futuras

* Dashboard com Streamlit
* Dashboard com Power BI
* Integração com AWS S3
* Armazenamento em Data Lake
* Testes automatizados
* Monitoramento e alertas
* CI/CD com GitHub Actions
* Deploy em ambiente cloud

---

# 📚 Referência

Projeto base utilizado para estudo:

* Luiza Vieira (vbluuiza)
* Pipeline ETL Weather Data Tutorial

O objetivo deste repositório é exclusivamente educacional, servindo como prática dos conceitos de Engenharia de Dados.

---

# 👨‍💻 Autor

**Jeff Souza**

GitHub: https://github.com/0Jeffo

LinkedIn: https://www.linkedin.com/in/seu-linkedin

---

⭐ Se este projeto foi útil para você, considere deixar uma estrela no repositório.
