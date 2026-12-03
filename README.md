<div align="center">

# 🤖 AIOps – Transformando Ruídos em Informações Pertinentes ⚠️

*Menos alerta falso. Mais decisão certa.*

[![Abrir demo online](https://img.shields.io/badge/Abrir_demo_online-F2589B?style=for-the-badge&logo=streamlit&logoColor=white)](https://aiops-outech.streamlit.app)
&nbsp;
![Python](https://img.shields.io/badge/Python-3.12-A992F5?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-8F7FE0?style=for-the-badge&logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-F2589B?style=for-the-badge&logo=streamlit&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-A992F5?style=for-the-badge)
![RAG](https://img.shields.io/badge/RAG-C2306F?style=for-the-badge)

**Projeto 03 · OUTTECH · Processamento de Linguagem Natural · Fatec Cotia**

[**▶ Acessar a plataforma**](https://aiops-outech.streamlit.app) · [Como rodar](#-como-rodar-localmente) · [Arquitetura](#-arquitetura) · [API](#-api)

</div>

---

## Problemática 

Equipes de operação de TI recebem milhares de alertas por dia. Quase todos são repetidos, rotineiros ou irrelevantes, mas **um deles** pode ser o que está derrubando o pagamento dos clientes. Esse efeito é conhecido como *fadiga de alertas*: quando tudo grita, ninguém escuta.

O **AIOps** é um sistema que lê os logs, **agrupa** os alertas repetidos em incidentes, **classifica** o que é crítico, e **responde em português, citando a fonte**, o que aconteceu. A relevância de cada incidente **aprende com a interação da equipe**: um 👍, um 👎 ou abrir os logs brutos mudam o ranking na hora.

> Este é um projeto acadêmico da disciplina de PLN (Ciência de Dados, Fatec Cotia). Os dados são **sintéticos**.

## Demonstração online

A plataforma está hospedada no Streamlit Community Cloud:

### 👉 [AIOps – Outech](https://aiops-outech.streamlit.app)

| O que você pode fazer | Onde |
| --- | --- |
| Ver os incidentes ordenados por relevância e dar feedback (👍 / 👎) | **Gerente** |
| Perguntar em linguagem natural e ver as fontes citadas | **Perguntar** |
| Consultar o banco, os vetores e a arquitetura em execução | **Dados e sistema** |
| Escolher o modelo de linguagem e ver as métricas do classificador | **Configuração** |
| Comparar estimado × real (redução de ruído e tempo de resolução) | **Direção** |
| Resumir um trecho de log: severidade, causa provável e ação | **Resumir logs** |

> ⏱️ Apps gratuitos do Streamlit "dormem" após alguns dias sem acesso. Se aparecer um botão de reativar, clique nele e aguarde cerca de um minuto.

## Funcionalidades

- **Agrupamento de alertas:** mil logs viram vinte incidentes, em vez de uma enxurrada de notificações.
- **Classificação por relevância:** separa o que é crítico do que é rotina, e nunca esconde um alerta crítico (há um piso de relevância).
- **Ranking que aprende:** cada interação (👍, 👎, abrir logs, perguntar sobre o incidente) ajusta a ordem, com peso que diminui com o tempo e uma vaga de exploração para evitar viés de popularidade.
- **Perguntas em português (RAG):** a resposta é gerada a partir de trechos recuperados do banco vetorial e **cita as fontes**, em vez de inventar.
- **Três modos de IA, escolhidos em tempo de execução:**
  - **Local (Ollama):** gratuito, roda no computador do usuário, sem custo de tokens e sem os dados saírem da empresa.
  - **Nuvem (DeepSeek):** melhor qualidade, com custo por token.
  - **Sem IA:** resposta extrativa, custo zero. É também o plano B automático quando o modelo está fora do ar.
- **Resumo de logs:** severidade, causa provável e ação sugerida para um trecho colado ou selecionado.
- **Duas interfaces:** painel em **Streamlit** e painel em **HTML**, com plug-in de navegador (simulado) para resumir logs em qualquer página.

## Arquitetura

```mermaid
flowchart LR
    U([Equipe de TI]) --> F[Front-end<br/>Streamlit · HTML]
    F -->|HTTP| A[API FastAPI]
    A --> DB[(Banco relacional<br/>PostgreSQL · SQLite)]
    A --> V[(ChromaDB<br/>busca por similaridade)]
    A --> R[Ranking por interação]
    A --> L{{Modelo de linguagem}}
    L --> O[Ollama · local]
    L --> D[DeepSeek · nuvem]
    L --> E[Resposta extrativa]

    classDef lilac fill:#A992F5,stroke:#6B52C9,color:#0A0640;
    classDef mag fill:#F2589B,stroke:#C2306F,color:#ffffff;
    classDef teal fill:#34D6C3,stroke:#0F8F82,color:#0A0640;
    class F,A lilac;
    class DB,V teal;
    class L,R mag;
```

**Fluxo de uma pergunta:** a pergunta vira um vetor → o ChromaDB devolve os trechos de log mais parecidos → o back-end junta esses trechos ao ranking por interação → o modelo escolhido redige a resposta citando as fontes. Se o modelo falhar, o sistema responde de forma extrativa, sem quebrar.

## Stack Tecnológica

| Camada | Tecnologias |
| --- | --- |
| Back-end | Python, FastAPI, Uvicorn |
| Banco de dados | SQLAlchemy 2 com PostgreSQL (produção) ou SQLite (demo) |
| Busca vetorial (RAG) | ChromaDB (distância cosseno), embeddings `hash-1024` |
| Linguagem | Ollama (`qwen2.5:3b`), DeepSeek, resposta extrativa |
| Front-end | Streamlit e HTML/CSS/JavaScript puro |
| Testes | pytest (35 testes) |

## Como rodar localmente?

**Pré-requisitos:** Python 3.12 (ou superior) e Git. Para o modelo local, o [Ollama](https://ollama.com) instalado e aberto.

```powershell
# 1. Clone o repositório
git clone https://github.com/SEU-USUARIO/NOME-DO-REPO.git
cd NOME-DO-REPO

# 2. Crie e ative o ambiente virtual
python -m venv .venv
.\.venv\Scripts\Activate.ps1        # Linux/macOS: source .venv/bin/activate

# 3. Instale as dependências
pip install -r requirements.txt
pip install -r requirements-streamlit.txt

# 4. Configure o ambiente
Copy-Item .env.example .env         # Linux/macOS: cp .env.example .env
```

### Opção A — Interface Streamlit

```powershell
streamlit run streamlit_app.py
```

Abre em `http://localhost:8501`. Se a API não estiver rodando, o Streamlit usa o **back-end embutido** (o rodapé do menu mostra "Back-end embutido").

### Opção B — API + interface HTML

```powershell
uvicorn app.main:app --reload --port 8000
```

- Painel HTML: `http://localhost:8000/app/`
- Documentação interativa da API: `http://localhost:8000/docs`
- Saúde do sistema: `http://localhost:8000/health`

No primeiro start, os logs são carregados no banco e indexados no ChromaDB automaticamente (1.000 logs, 1.020 vetores).

### Rodar os testes

```powershell
pytest
```

## 🤖 Modelos de linguagem

| Modo | Custo | Quando usar | Como ativar |
| --- | --- | --- | --- |
| **Local** (Ollama) | Grátis | Cliente que não quer gastar tokens ou não pode enviar dados para fora | Instale o Ollama, baixe o modelo (`ollama pull qwen2.5:3b`), deixe-o aberto e escolha **Local** em *Configuração* |
| **Nuvem** (DeepSeek) | Por token | Melhor qualidade de resposta | Defina `DEEPSEEK_API_KEY` e escolha **Nuvem** em *Configuração* |
| **Sem IA** | Zero | Contingência ou demonstração offline | Escolha **Sem IA** em *Configuração* |

> O modelo local usa a CPU e a primeira resposta é a mais lenta. Use o botão de *aquecer* em *Configuração* antes de uma apresentação.

### Variáveis de ambiente

Copie `.env.example` para `.env` e ajuste. **Nunca** coloque chaves no `.env.example` nem envie o `.env` ao GitHub (ele já está no `.gitignore`).

| Variável | Descrição | Padrão |
| --- | --- | --- |
| `LLM_PROVIDER` | `ollama`, `deepseek` ou `off` | veja `.env.example` |
| `DEEPSEEK_API_KEY` | Chave da API do DeepSeek | vazio |
| `OLLAMA_MODEL` | Modelo local | `qwen2.5:3b` |
| `DATABASE_URL` | Banco de dados | SQLite em `data/aiops.db` |
| `CHROMA_DIR` | Pasta do índice vetorial | `data/chroma` |

## ☁️ Publicar no Streamlit Community Cloud

1. Suba o projeto para o GitHub (sem o `.env`).
2. Em [share.streamlit.io](https://share.streamlit.io), clique em **Create app**, escolha o repositório, a branch `main` e o arquivo `streamlit_app.py`.
3. Em **Advanced settings**, selecione **Python 3.12** e cole em **Secrets**:

```toml
LLM_PROVIDER = "deepseek"
DEEPSEEK_API_KEY = "sua-chave-aqui"
```

4. Clique em **Deploy**. Para trocar a chave depois: **⋮ → Settings → Secrets**, salve e use **Reboot app**.

> Na nuvem, o **modelo local não existe** (o Ollama roda no seu computador), e o banco e o índice vetorial são recriados quando o app reinicia. Para a versão publicada, use DeepSeek ou *Sem IA*.

## 🔌 API

| Método | Rota | Descrição |
| --- | --- | --- |
| `GET` | `/health` | Estado do sistema, vetores indexados e modelo ativo |
| `GET` | `/alerts` | Incidentes ordenados por relevância |
| `GET` | `/alerts/{id}/logs` | Logs brutos de um incidente |
| `GET` | `/alerts/{id}/explain` | Por que o incidente tem essa relevância |
| `POST` | `/feedback` | Registra uma interação (👍, 👎, abrir logs, etc.) |
| `POST` | `/ask` | Pergunta em linguagem natural, com fontes |
| `POST` | `/summarize` | Resume um trecho de log |
| `GET` | `/logs` | Consulta direta aos logs, com filtros |
| `GET` | `/metrics` | Indicadores e dados do banco |
| `GET` `POST` | `/llm` | Consulta e troca o modelo de linguagem |
| `POST` | `/llm/warmup` | Aquece o modelo local |
| `POST` | `/admin/reindex` | Reconstrói o índice vetorial |

## 🗂️ Estrutura do projeto

```text
.
├── app/                    # Back-end (FastAPI, RAG, ranking, banco, LLM)
├── web/                    # Front-end em HTML, CSS e JavaScript + plug-in
├── data/                   # Logs sintéticos e incidentes
├── scripts/                # Utilitários (ex.: simulação de interações)
├── tests/                  # Testes automatizados (pytest)
├── .streamlit/config.toml  # Tema do Streamlit
├── streamlit_app.py        # Interface Streamlit
├── streamlit_style.py      # Estilo (CSS) da interface Streamlit
├── requirements.txt
├── requirements-streamlit.txt
└── .env.example            # Modelo de configuração (sem chaves)
```

## Limitações do Projeto

- Os dados são **sintéticos**: 1.000 logs e 20 incidentes.
- As métricas do classificador mostradas em *Configuração* (acurácia, F1) são **simuladas**.
- Os embeddings atuais (`hash-1024`) são leves e não semânticos. Há suporte opcional a `sentence-transformers`, que melhora a busca.
- O plug-in de navegador é uma **demonstração simulada**.
- Em produção na nuvem gratuita, o armazenamento é temporário: interações e índice são recriados quando o app reinicia.

## Próximos passos previstos

- [ ] Treinar o classificador de relevância com dados reais
- [ ] Integrar a ferramentas de monitoramento dos clientes
- [ ] Trocar os embeddings por um modelo semântico
- [ ] Persistir banco e índice em um serviço gerenciado

## Equipe de Desenvolvimento 🌐

| Pessoa | Papel |
| --- | --- |
| [**Maria Eduarda da Cruz de Camargo**](https://linkedin.com/in/maria-camargo-ds/) | Ciência de Dados, 5º semestre – [GitHub](https://github.com/mariacamargo-ds) |
| [**Gabriele de Souza Oliveira**]()| Ciência de Dados, 3º semestre – [GitHub]()|
| [**Prof. Dr. Braz Isaías da Silva Júnior**](https://www.linkedin.com/in/izaiassilvajr/) | Scrum Master |

**Fatec Cotia** · Centro Paula Souza · Processamento de Linguagem Natural · Projeto 03 · OUTTECH

---

</div>
