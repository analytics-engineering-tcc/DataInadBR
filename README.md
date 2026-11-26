# DataInadBR

**Engenharia de Dados aplicada à Análise e Monitoramento da Inadimplência no Brasil: dos Dados Abertos ao Dashboard**

Trabalho de Conclusão de Curso (TCC) do Bacharelado em Sistemas de Informação — IFBA Campus Vitória da Conquista.

**Autora:** Caroline Feitosa dos Santos  
**Orientador:** Prof. Dr. Luis Paulo da Silva Carvalho  
**Período:** 2026

---

## Sobre o Projeto

O DataInadBR é um pipeline completo de engenharia de dados que coleta, transforma e disponibiliza indicadores públicos relacionados à inadimplência do crédito ao consumidor no Brasil. O projeto segue a **arquitetura Medallion** (Bronze → Silver → Gold) e utiliza ferramentas modernas de engenharia de dados para transformar dados brutos de APIs públicas em um dashboard interativo.

### Fontes de Dados

| Fonte | Séries / Indicadores |
|-------|---------------------|
| **BCB SGS API** | Taxa Selic, inadimplência PF/PJ, concessões de crédito, spread bancário, juros cartão de crédito, comprometimento de renda, provisão para créditos de liquidação duvidosa, carteira inadimplente |
| **IBGE** | Taxa de desemprego (PNAD Contínua), IPCA (inflação) |
| **IPEAdata** | PIB mensal, rendimento real habitual do trabalho |

### Arquitetura

```
APIs Públicas (BCB, IBGE, IPEAdata)
        │
        ▼
   ┌─────────┐
   │  Bronze  │  Dados brutos em CSV + PostgreSQL
   └────┬────┘
        │  dbt (views)
        ▼
   ┌─────────┐
   │  Silver  │  Dados limpos, tipados e deduplicados
   └────┬────┘
        │  dbt (tables)
        ▼
   ┌─────────┐
   │   Gold   │  Fato + dimensão para análise
   └────┬────┘
        │  Exportação JSON
        ▼
   ┌───────────┐
   │ Dashboard  │  HTML/JS com Chart.js
   └───────────┘
```

**Orquestração:** Apache Airflow executa duas DAGs programadas mensalmente:
1. `coleta_bronze` — 4 tasks paralelas de coleta (BCB principal, BCB complementar, IBGE, IPEAdata)
2. `transformacao_dbt` — dbt run → dbt test → exportação de JSONs para o dashboard

---

## Stack Tecnológica

| Componente | Tecnologia |
|-----------|-----------|
| Linguagem | Python 3.13+ |
| Banco de Dados | PostgreSQL 15 |
| Orquestração | Apache Airflow 3.x |
| Transformação | dbt Core (dbt-postgres) |
| Dashboard | HTML, JavaScript, Chart.js 4.4.4 |
| Infraestrutura | Docker (PostgreSQL), UTM/QEMU (VM Ubuntu) |
| Versionamento | Git + GitHub |

---

## Estrutura do Projeto

```
DataInadBR/
├── dags/                          # DAGs do Airflow
│   ├── dag_coleta_bronze.py       # Coleta de dados das APIs públicas
│   └── dag_transformacao_dbt.py   # Transformação dbt + exportação JSON
├── scripts/                       # Scripts de coleta
│   ├── 01_coleta_bcb.py           # BCB — séries principais (inadimplência PF/PJ)
│   ├── 02_coleta_bcb_complementar.py  # BCB — séries complementares (Selic, spread, etc.)
│   ├── 03_coleta_ibge.py          # IBGE — desemprego e IPCA
│   ├── 04_coleta_ipeadata.py      # IPEAdata — PIB e rendimento real
│   └── exportar_gold_json.py      # Exporta tabelas Gold para JSON
├── inadimplencia_dbt/             # Projeto dbt
│   ├── dbt_project.yml
│   ├── models/
│   │   ├── silver/                # Views — staging limpo
│   │   │   ├── stg_bcb_inadimplencia.sql
│   │   │   ├── stg_ibge_indicadores.sql
│   │   │   ├── stg_ipeadata_indicadores.sql
│   │   │   ├── sources.yml
│   │   │   └── schema.yml         # Testes not_null
│   │   └── gold/                  # Tables — fato e dimensão
│   │       ├── fct_inadimplencia_mensal.sql
│   │       └── dim_tempo.sql
│   └── macros/
│       └── custom_schema.sql      # Roteamento de schemas
├── dashboard/                     # Dashboard interativo
│   ├── index.html                 # Página principal com gráficos
│   ├── logo_ifba.png
│   └── data/                      # JSONs exportados pelo pipeline
│       ├── fct_inadimplencia_mensal.json
│       ├── dim_tempo.json
│       └── kpis_ultimo_mes.json
├── data/                          # Dados brutos (CSVs da camada Bronze)
│   └── bronze/
├── docker-compose.yml             # PostgreSQL containerizado
├── docs/                          # Documentação adicional
├── notebooks/                     # Notebooks exploratórios
├── .env                           # Variáveis de ambiente (não versionado)
└── README.md
```

---

## Pré-requisitos

- Python 3.13+
- PostgreSQL 15
- Docker e Docker Compose (para PostgreSQL no Mac)
- Git

---

## Instalação e Configuração

### 1. Clonar o repositório

```bash
git clone https://github.com/analytics-engineering-tcc/DataInadBR.git
cd DataInadBR
```

### 2. Criar e ativar o ambiente virtual

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Instalar dependências

```bash
pip install --break-system-packages apache-airflow dbt-postgres pandas requests sqlalchemy python-dotenv
```

### 4. Configurar o banco de dados

**Com Docker (recomendado):**
```bash
docker compose up -d
```

**Ou PostgreSQL nativo:** crie o banco `inadimplencia` com usuário `tcc`.

### 5. Configurar variáveis de ambiente

Crie o arquivo `.env` na raiz do projeto:

```env
DB_USER=tcc
DB_PASSWORD=tcc123
DB_HOST=localhost
DB_PORT=5432
DB_NAME=inadimplencia
```

### 6. Criar os schemas no banco

```sql
CREATE SCHEMA IF NOT EXISTS bronze;
CREATE SCHEMA IF NOT EXISTS silver;
CREATE SCHEMA IF NOT EXISTS gold;
```

### 7. Criar pasta de dados

```bash
mkdir -p data/bronze
```

---

## Execução

### Via Airflow (recomendado)

```bash
# Definir variáveis de ambiente
export DB_USER=tcc DB_PASSWORD=tcc123 DB_HOST=localhost DB_PORT=5432 DB_NAME=inadimplencia

# Iniciar o Airflow
airflow standalone
```

Acesse `http://localhost:8080` (Airflow). Para obter a senha de login:

```bash
cat ~/airflow/simple_auth_manager_passwords.json.generated
```

O usuário padrão é `admin`. Despause as DAGs e acione:
1. **coleta_bronze** — coleta os dados das APIs
2. **transformacao_dbt** — transforma e exporta para o dashboard

### Via linha de comando (manual)

```bash
# Coleta
python scripts/01_coleta_bcb.py
python scripts/02_coleta_bcb_complementar.py
python scripts/03_coleta_ibge.py
python scripts/04_coleta_ipeadata.py

# Transformação dbt
cd inadimplencia_dbt
dbt run
dbt test
cd ..

# Exportação JSON
python scripts/exportar_gold_json.py
```

### Visualizar o dashboard

```bash
cd dashboard
python3 -m http.server 8081
```

Acesse `http://localhost:8081` no navegador.

> **Nota:** O Airflow usa a porta 8080, por isso o dashboard é servido na porta 8081. Se o Airflow não estiver rodando, pode usar a porta 8080.

---

## Modelos dbt

### Silver (Views — Staging)

| Modelo | Descrição |
|--------|-----------|
| `stg_bcb_inadimplencia` | Dados BCB limpos e deduplicados |
| `stg_ibge_indicadores` | Indicadores IBGE padronizados |
| `stg_ipeadata_indicadores` | Indicadores IPEAdata padronizados |

### Gold (Tables — Analítico)

| Modelo | Descrição |
|--------|-----------|
| `fct_inadimplencia_mensal` | Tabela fato com todos os indicadores mensais consolidados |
| `dim_tempo` | Dimensão temporal (ano, mês, trimestre) |

### Testes de qualidade

7 testes `not_null` configurados em `schema.yml` validando campos críticos (`data_ref`, `valor`, `serie`).

### Documentação e Lineage Graph

O dbt gera documentação automática com um grafo de linhagem que mostra as dependências entre sources, models e testes:

```bash
cd inadimplencia_dbt
dbt docs generate
dbt docs serve --port 8082
```

Acesse `http://localhost:8082` no navegador. Clique no ícone de lineage graph (canto inferior direito) para visualizar o fluxo completo: Sources (Bronze) → Silver (3 views) → Gold (2 tabelas).

---

## Dashboard

O dashboard interativo exibe:

- **KPIs** do último mês disponível (inadimplência PF/PJ, Selic, desemprego, IPCA, PIB)
- **6 gráficos de linha** com evolução temporal dos indicadores
- **4 gráficos de dispersão** mostrando correlações entre variáveis
- **Filtros de período** (mês/ano inicial e final)

Construído com HTML puro, JavaScript e Chart.js 4.4.4, sem dependências de servidor — consome JSONs estáticos exportados pelo pipeline.

---

## Execução na VM (Máquina Virtual)

O projeto inclui uma máquina virtual Ubuntu preparada para execução completa do pipeline, sem necessidade de instalar nada além do virtualizador.

### Especificações da VM

| Item | Detalhe |
|------|---------|
| Sistema | Ubuntu 26.04 LTS (aarch64) |
| Virtualização | UTM (macOS) / QEMU (Linux/Windows) |
| Hostname | `datainadbr` |
| Usuário | `tcc` / Senha: `tcc123` |
| Projeto | `~/DataInadBR` |
| PostgreSQL | 15 (nativo, já configurado) |
| Python | 3.14 |
| Airflow | 3.4.0 |
| dbt Core | dbt-postgres instalado |

### Passo a passo para rodar na VM

#### 1. Importar e abrir a VM

**Download da VM:** [Google Drive — DataInadBR.utm](https://drive.google.com/drive/folders/1kGMpnztOLPdC7dXdl8_oT8vF97rPeh80?usp=drive_link)

**macOS (UTM):**
1. Instale o [UTM](https://mac.getutm.app/) (gratuito na App Store ou site oficial)
2. Faça download do arquivo `DataInadBR.utm` pelo link acima
3. Dê duplo clique no arquivo `.utm` — o UTM importa automaticamente
4. Clique em **▶** para iniciar a VM
5. Aguarde o boot até a tela de login (usuário: `tcc`, senha: `tcc123`)

**Linux (QEMU):**
1. Instale o QEMU: `sudo apt install qemu-system-aarch64`
2. Extraia o conteúdo do arquivo `.utm` (é um pacote com as imagens de disco dentro)
3. Localize o arquivo `.qcow2` dentro da pasta extraída
4. Inicie com:
```bash
qemu-system-aarch64 \
  -machine virt \
  -cpu host \
  -accel kvm \
  -m 2048 \
  -drive file=DataInadBR.qcow2,format=qcow2 \
  -nographic
```

**Windows (QEMU):**
1. Instale o [QEMU para Windows](https://qemu.weilnetz.de/w64/)
2. Siga os mesmos passos do Linux, executando no terminal (PowerShell ou CMD)

> **Nota:** O professor orientador utiliza Linux, portanto o QEMU é o caminho recomendado para a banca.

#### 2. Acessar via SSH (do computador host)

```bash
ssh tcc@192.168.64.2
```

Senha: `tcc123`

> **Nota:** O IP pode variar. Caso não conecte, verifique o IP da VM com `ip addr` diretamente no terminal da VM.

#### 3. Ativar o ambiente e variáveis

```bash
cd ~/DataInadBR
source venv/bin/activate
export DB_USER=tcc DB_PASSWORD=tcc123 DB_HOST=localhost DB_PORT=5432 DB_NAME=inadimplencia
```

#### 4. Verificar que o PostgreSQL está rodando

```bash
sudo systemctl status postgresql
```

Se não estiver ativo:

```bash
sudo systemctl start postgresql
```

#### 5. Iniciar o Airflow

```bash
airflow standalone
```

Aguarde até aparecer a mensagem "Airflow is ready" no terminal.

#### 6. Obter a senha do Airflow

Em outro terminal SSH (`ssh tcc@192.168.64.2`):

```bash
cat ~/airflow/simple_auth_manager_passwords.json.generated
```

#### 7. Acessar o Airflow no navegador (do host)

Acesse `http://192.168.64.2:8080` e faça login com usuário `admin` e a senha obtida no passo anterior.

#### 8. Executar o pipeline

1. Despause a DAG **coleta_bronze** (toggle à esquerda do nome)
2. Clique em **▶ Acionar** para disparar a coleta
3. Aguarde todas as 4 tarefas ficarem verdes (aproximadamente 3-5 minutos)
4. Despause a DAG **transformacao_dbt**
5. Clique em **▶ Acionar** para disparar a transformação
6. Aguarde as 3 tarefas ficarem verdes (dbt run → dbt test → exportar JSON)

#### 9. Executar o dbt manualmente (opcional)

Para rodar o dbt diretamente pelo terminal e visualizar a documentação:

```bash
# Ativar o ambiente virtual (obrigatório)
source ~/DataInadBR/venv/bin/activate

cd ~/DataInadBR/inadimplencia_dbt

# Executar os modelos (materializa Silver e Gold)
dbt run

# Executar os 7 testes de qualidade
dbt test

# Gerar e servir a documentação com lineage graph
dbt docs generate
dbt docs serve --host 0.0.0.0 --port 8082
```

Acesse `http://192.168.64.2:8082` no navegador do host para ver a documentação e o grafo de linhagem.

#### 10. Visualizar o dashboard

Em outro terminal SSH:

```bash
cd ~/DataInadBR/dashboard
python3 -m http.server 8081
```

Acesse `http://192.168.64.2:8081` no navegador do host.

#### 11. Acessar o banco de dados externamente (DBeaver)

Para conectar o DBeaver (ou outro cliente SQL) do computador host ao PostgreSQL da VM, é necessário liberar conexões externas:

```bash
# Liberar o PostgreSQL para aceitar conexões de qualquer IP
sudo sed -i "s/#listen_addresses = 'localhost'/listen_addresses = '*'/" /etc/postgresql/15/main/postgresql.conf

# Adicionar regra de autenticação para conexões externas
echo "host    all    all    0.0.0.0/0    md5" | sudo tee -a /etc/postgresql/15/main/pg_hba.conf

# Definir senha do usuário tcc (necessário para autenticação md5)
sudo -u postgres psql -c "ALTER USER tcc PASSWORD 'tcc123';"

# Reiniciar o PostgreSQL para aplicar as alterações
sudo systemctl restart postgresql
```

No DBeaver, crie uma nova conexão PostgreSQL com:

| Campo | Valor |
|-------|-------|
| Host | `192.168.64.2` (IP da VM) |
| Port | `5432` |
| Database | `inadimplencia` |
| Username | `tcc` |
| Password | `tcc123` |

Após conectar, expanda os schemas `bronze`, `silver` e `gold` para visualizar as tabelas e views criadas pelo pipeline.

#### Resumo de portas na VM

| Porta | Serviço | URL no host |
|-------|---------|-------------|
| `5432` | PostgreSQL | DBeaver → `192.168.64.2:5432` |
| `8080` | Apache Airflow | `http://192.168.64.2:8080` |
| `8081` | Dashboard | `http://192.168.64.2:8081` |
| `8082` | dbt docs | `http://192.168.64.2:8082` |

---

## Licença

Projeto acadêmico — IFBA Campus Vitória da Conquista, 2026.

---

## Repositório

[github.com/analytics-engineering-tcc/DataInadBR](https://github.com/analytics-engineering-tcc/DataInadBR)