# DIO Agent — Mentor de Cibersegurança

## Sobre o projeto

Este projeto consiste na evolução do DIO Agent, desenvolvido pela Digital Innovation One (DIO), com uma especialização voltada à análise defensiva de vulnerabilidades e fundamentos de segurança da informação.

O objetivo é transformar o agente em um mentor de cibersegurança capaz de compreender cenários, identificar possíveis vulnerabilidades, avaliar riscos e orientar medidas de correção de maneira responsável e didática.

A especialização foi desenvolvida por meio de arquivos Markdown, sem necessidade de treinamento ou alteração do modelo de inteligência artificial.

## Objetivos

- Identificar vulnerabilidades em aplicações e infraestruturas.
- Avaliar impacto, probabilidade e severidade dos riscos.
- Aplicar os princípios de confidencialidade, integridade e disponibilidade.
- Orientar boas práticas de segurança da informação.
- Incentivar a análise contextual antes de sugerir procedimentos.
- Promover o desenvolvimento seguro de aplicações.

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

### 1. Skill: Vulnerability Analysis

Foi criada uma skill específica para orientar o agente durante análises de vulnerabilidades.

O processo contempla:

- Compreensão do contexto e da autorização;
- Identificação de possíveis falhas;
- Avaliação de impacto e probabilidade;
- Classificação de severidade;
- Recomendações de correção;
- Orientações para validação das medidas implementadas.

### 2. Base de conhecimento

Arquivo: `agent/knowledge/security-basics.md`

Contém conceitos fundamentais de segurança da informação, incluindo:

- Vulnerabilidade;
- Ameaça;
- Risco;
- Tríade CID;
- Boas práticas de segurança;
- Referências OWASP, MITRE ATT&CK e NIST.

### 3. Personalização da persona

Arquivo: `agent/persona.md`

O agente recebeu orientações para atuar como mentor de cibersegurança, priorizando uma abordagem defensiva, didática e responsável.

### 4. Registro da skill

Arquivo: `AGENTS.md`

A nova habilidade foi adicionada à tabela de skills disponíveis, permitindo que o agente reconheça quando deve utilizar o processo de análise de vulnerabilidades.

## Como utilizar

1. Acesse o repositório e obtenha os arquivos do projeto.
2. Prepare o ambiente conforme as instruções do projeto original DIO Agent.
3. Instale e configure o Hermes seguindo sua documentação oficial.
4. Abra o terminal na pasta do projeto.
5. Inicie o agente utilizando o harness compatível e siga as orientações do README original.

## Melhoria implementada

A principal melhoria foi a criação de um processo estruturado de análise de vulnerabilidades, com avaliação de riscos e recomendações defensivas.

O agente também foi orientado a compreender o contexto e verificar a autorização antes de sugerir testes ou comandos.

## Limitações

Este projeto documenta a especialização e as instruções adicionadas ao agente. Não foram realizados testes práticos de execução ou validação de vulnerabilidades nesta entrega.

## Tecnologias e referências

- Markdown
- Git e GitHub
- DIO Agent
- Hermes
- OWASP
- MITRE ATT&CK
- NIST Cybersecurity Framework

## Autoria

Projeto educacional desenvolvido como atividade prática de especialização do DIO Agent em fundamentos de cibersegurança.

Repositório baseado no projeto original da [Digital Innovation One](https://github.com/digitalinnovationone/dio-agent).

