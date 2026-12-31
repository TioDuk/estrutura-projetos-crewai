# Estrutura de Projetos com CrewAI

Projeto do curso da DIO "Criando Agentes de IA com CrewAI". Um Flow com três agentes (planejador, redator e editor) escreve um post de blog em `output/post.md`.

## Como criar e executar

```bash
crewai create flow estruturas_projetos_crewai   # só para criar do zero
cd estruturas_projetos_crewai
crewai install
crewai run
```

Antes do primeiro `crewai run`, copie `.env.example` para `.env` e preencha:

```
GEMINI_API_KEY=sua_chave_aqui
MODEL=gemini/gemini-3.5-flash-lite
```

## Estrutura

```
estruturas_projetos_crewai/
├── src/my_first_flow/
│   ├── main.py
│   ├── crews/content_crew/
│   │   ├── config/
│   │   │   ├── agents.yaml
│   │   │   └── tasks.yaml
│   │   └── content_crew.py
│   └── tools/custom_tool.py
├── output/post.md
├── .env.example
├── pyproject.toml
└── uv.lock
```

| Arquivo | Para que serve |
|---|---|
| `main.py` | Ponto de entrada: define o tema e executa planejar → escrever → salvar |
| `agents.yaml` | Papel, objetivo e história de cada agente |
| `tasks.yaml` | Tarefas de planejar, escrever e revisar |
| `content_crew.py` | Monta a equipe a partir dos arquivos YAML |
| `custom_tool.py` | Exemplo de ferramenta personalizada |
| `output/post.md` | Post gerado (sobrescrito a cada execução) |
| `.env.example` | Modelo do `.env`, que não vai para o Git |
| `pyproject.toml` | Dependências do projeto |
| `uv.lock` | Versões travadas das dependências |

> O pacote interno mantém o nome `my_first_flow`.
