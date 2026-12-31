# Estrutura de Projetos com CrewAI

Projeto do curso da DIO "Criando Agentes de IA com CrewAI" (atividade Estrutura de Projetos).

Um Flow com três agentes (planejador, redator e editor) que escreve um post de blog e salva em `output/post.md`. Os agentes e as tarefas estão em português.

## Como rodar

```bash
crewai create flow estrutura_projetos_crewai
crewai install
crewai run
```

Antes do primeiro `run`, copie o `.env.example` para `.env` e coloque sua chave:

```
GEMINI_API_KEY=sua_chave_aqui
MODEL=gemini/gemini-3.5-flash-lite
```

## Estrutura

```
estruturas_projetos_crewai/
├── src/
│   └── my_first_flow/
│       ├── main.py
│       ├── crews/
│       │   └── content_crew/
│       │       ├── config/
│       │       │   ├── agents.yaml
│       │       │   └── tasks.yaml
│       │       └── content_crew.py
│       └── tools/
│           └── custom_tool.py
├── output/
│   └── post.md
├── .env.example
├── .gitignore
├── pyproject.toml
└── uv.lock
```

## Principais arquivos e pastas

- `src/my_first_flow/main.py` — ponto de entrada do Flow: define o tema e encadeia planejar → escrever → salvar.
- `src/my_first_flow/crews/content_crew/config/agents.yaml` — os três agentes (planejador, redator e editor), com papel, objetivo e backstory.
- `src/my_first_flow/crews/content_crew/config/tasks.yaml` — as três tarefas (planejar, escrever e revisar o post) e o arquivo de saída.
- `src/my_first_flow/crews/content_crew/content_crew.py` — liga os agentes e as tarefas do YAML ao Crew.
- `src/my_first_flow/tools/custom_tool.py` — ferramenta personalizada do projeto (exemplo do scaffold).
- `output/post.md` — o post gerado pelo Flow. Cada `run` sobrescreve este arquivo.
- `.env.example` — modelo do `.env` (chaves de API e modelo usado). O `.env` real não vai para o Git.
- `pyproject.toml` — dependências do projeto (gerenciado com `uv`).
- `uv.lock` — versões travadas das dependências.

Arquivos gerados pelo scaffold (`.claude/`, `AGENTS.md`, `CLAUDE.md`, `CURSOR.md`, `GEMINI.md`, `skills-lock.json`) não precisam de edição.

> O pacote interno ainda se chama `my_first_flow` (nome do scaffold); a pasta do projeto é `estruturas_projetos_crewai`.
