# DIO Agent — Mentor de Cibersegurança

## Sobre o projeto

Este projeto apresenta uma especialização do DIO Agent, desenvolvido pela Digital Innovation One (DIO), com foco em fundamentos de segurança da informação e análise defensiva de vulnerabilidades.

O objetivo é adaptar o agente para atuar como um mentor de cibersegurança, capaz de compreender cenários, identificar possíveis vulnerabilidades, avaliar riscos e recomendar medidas de correção de maneira responsável e didática.

A especialização foi realizada por meio da criação e organização de arquivos Markdown, sem necessidade de treinamento ou alteração do modelo de inteligência artificial.

## Objetivos

- Identificar possíveis vulnerabilidades em aplicações e infraestruturas.
- Avaliar impacto, probabilidade e severidade dos riscos.
- Aplicar os princípios de confidencialidade, integridade e disponibilidade.
- Orientar boas práticas de segurança da informação.
- Considerar o contexto e a autorização antes de sugerir procedimentos.
- Incentivar o desenvolvimento seguro de aplicações.

## Estrutura do projeto

```text
dio-agent-cybersecurity/
├── agent/
│   ├── knowledge/
│   │   └── security-basics.md
│   └── persona.md
├── skills/
│   └── vulnerability-analysis/
│       ├── SKILL.md
│       └── README.md
├── AGENTS.md
└── README.md
```

## Especialização desenvolvida

### 1. Análise de vulnerabilidades

Foi desenvolvida uma skill específica para orientar o agente durante análises de segurança.

O processo contempla:

- Compreensão do contexto e da autorização.
- Identificação de possíveis falhas.
- Avaliação de impacto e probabilidade.
- Classificação de severidade.
- Recomendações de correção.
- Orientações para validação das medidas implementadas.

### 2. Base de conhecimento

Arquivo: `agent/knowledge/security-basics.md`

Reúne conceitos fundamentais de segurança da informação:

- Vulnerabilidade.
- Ameaça.
- Risco.
- Tríade CID.
- Boas práticas de segurança.
- Referências OWASP, MITRE ATT&CK e NIST.

### 3. Personalização da persona

Arquivo: `agent/persona.md`

Define as orientações de comportamento do agente, priorizando uma abordagem defensiva, didática e responsável.

### 4. Registro das habilidades

Arquivo: `AGENTS.md`

Foi atualizado para incluir a nova habilidade na tabela de skills disponíveis, permitindo que o agente reconheça quando utilizar o processo de análise de vulnerabilidades.

## Como utilizar

A utilização depende do ambiente original do DIO Agent.

1. Obtenha os arquivos deste repositório.
2. Prepare o ambiente conforme as instruções do projeto original.
3. Configure o Hermes seguindo sua documentação oficial.
4. Integre os arquivos de especialização ao ambiente compatível.
5. Inicie o agente utilizando o procedimento definido pelo projeto original.

## Melhorias implementadas

A principal melhoria foi a criação de um processo estruturado de análise de vulnerabilidades, incluindo avaliação de riscos e recomendações defensivas.

O agente também recebeu orientações para considerar o contexto e verificar a autorização antes de recomendar testes ou procedimentos técnicos.

## Limitações

Este repositório documenta a especialização e as instruções desenvolvidas para o agente.

Não foram realizados testes práticos de execução ou validação de vulnerabilidades nesta entrega.

## Tecnologias e referências

- Markdown
- Git
- GitHub
- DIO Agent
- Hermes
- OWASP
- MITRE ATT&CK
- NIST Cybersecurity Framework

## Autoria

Projeto educacional desenvolvido como atividade prática de especialização do DIO Agent em fundamentos de cibersegurança.

Baseado no projeto original da Digital Innovation One:

https://github.com/digitalinnovationone/dio-agent
