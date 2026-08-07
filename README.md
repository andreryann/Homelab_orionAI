# Homelab_orionAI

# HomeLab IA

Laboratório pessoal de infraestrutura e IA, construído do zero em um notebook de 2011 para aprender — na prática — Linux, Docker, APIs, LLMs locais e engenharia de dados. Documentado passo a passo neste repositório.

## Por que esse projeto existe

A maioria dos tutoriais de "rode um LLM local" assume hardware moderno. Este projeto faz o oposto de propósito: usar um notebook antigo e limitado como restrição real, forçando decisões de engenharia — escolha de modelo, quantização, alocação de memória, otimização de containers — que hardware potente simplesmente esconde.

O objetivo não é só "funcionar". É documentar cada decisão, cada gargalo e cada solução, do jeito que um projeto de produção real exige.

## Hardware

| Componente | Especificação |
|---|---|
| Processador | Intel Core i3-2330M (2 núcleos / 4 threads, sem AVX2) |
| RAM | 12 GB |
| Armazenamento | SSD 240 GB |
| Sistema Operacional | Ubuntu Server 24.04 LTS |

**Restrição conhecida:** o i3-2330M (Sandy Bridge, 2011/2012) não suporta AVX2, o que limita significativamente a velocidade de inferência do llama.cpp/Ollama. O gargalo do projeto é CPU, não RAM. Essa limitação é tratada como parte do desafio, não como impedimento.

## Arquitetura

Tudo consolidado em uma única máquina, orquestrado via Docker Compose:

- **Ollama** — modelos locais pequenos e quantizados (Q4)
- **PostgreSQL** — dados da aplicação e histórico
- **FastAPI** — API para conversar com o modelo local
- **Open WebUI** — interface de uso e testes
- **PC principal** — desenvolvimento (VS Code) e acesso remoto via SSH

## Roadmap

- [ ] **Fase 1 — Levantamento de Hardware** ✅ specs confirmadas
- [ ] **Fase 2 — Infraestrutura** — Ubuntu Server, rede, SSH, usuários
- [ ] **Fase 3 — Linux** — terminal, permissões, serviços, processos
- [ ] **Fase 4 — Docker** — imagens, containers, volumes, Compose
- [ ] **Fase 5 — LLM Local** — Ollama, quantização, benchmarks de inferência
- [ ] **Fase 6 — APIs** — FastAPI consumindo o modelo local
- [ ] **Fase 7 — Banco de Dados** — PostgreSQL
- [ ] **Fase 8 — RAG** — embeddings, banco vetorial, recuperação de documentos
- [ ] **Fase 9 — Agentes** — ferramentas, memória, MCP, automações
- [ ] **Fase 10 — Projeto Final** — assistente pessoal local, documentação completa

## Benchmarks (em construção)

Uma das entregas centrais deste projeto: medir tempo de inferência real de diferentes modelos (1B, 3B, 7B, quantizações Q4/Q5) neste hardware específico. Dados serão publicados aqui conforme os testes avançam.

| Modelo | Quantização | Tempo/token | Observações |
|---|---|---|---|
| — | — | — | testes iniciando na Fase 5 |

## Diário técnico

Cada fase concluída gera uma entrada documentando o que foi feito, decisões tomadas e problemas encontrados. Ver [`/docs/diario.md`](./docs/diario.md) (em construção).

## Stack

`Ubuntu Server` `Docker` `Docker Compose` `Ollama` `FastAPI` `PostgreSQL` `Open WebUI` `Python`

## Autor

André — Technical Support Analyst em transição para Backend Python, estudante de Ciência da Computação (UNINTER). Projeto documentado também em posts no [LinkedIn].
