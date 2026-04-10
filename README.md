# SMA Architecture: Multi-Agent Framework

![Status](https://img.shields.io/badge/Status-Stable-success)
![Version](https://img.shields.io/badge/Version-2.1-blue)
![Architecture](https://img.shields.io/badge/Architecture-SMA-orange)
![Tech Stack](https://img.shields.io/badge/Stack-PHP%20%7C%20MySQL%20%7C%20Tailwind-purple)
![License](https://img.shields.io/badge/License-MIT-green)

### Orquestração Inteligente & Segregação de Responsabilidades

A **SMA Architecture (Stoke-MultiAgent)** é um framework de desenvolvimento projetado por **Jhones Sena** para orquestrar múltiplos agentes de IA em fluxos de trabalho complexos. Focado em escalabilidade, segurança e design de alta performance (SaaS), o framework elimina conflitos entre Back-end, Banco de Dados e UI através de um rígido Protocolo de Contratos.

---

## 🏗️ O Time de Elite (Agents Stack)

| Agente | Perfil | Especialidade & Stack |
| :--- | :--- | :--- |
| **AGDEV** | Arquiteto | PHP POO, Service Pattern, Clean Code e Lógica de Negócio. |
| **AGUX** | Designer | UI Premium, Tailwind CSS e Reatividade com Alpine.js. |
| **AGBD** | DBA | Modelagem MySQL, Indexação, ACID e Query Optimization. |
| **AGMP** | FinOps | Gateways de Pagamento (MercadoPago) e Segurança de Webhooks. |
| **AGQA** | Auditor | Validação de Fluxos, Chaos Engineering e Auditoria de Logs. |
| **AGSEC** | Guardião | Segurança Ofensiva, LGPD, JWT e Sanitização de Dados. |
| **AGDOC** | Cérebro | Gestão de Conhecimento, Diagramas UML e Engenharia de Prompts. |

---

## 📡 Protocolo de Inter-Comunicação (Handover)

A harmonia do sistema reside no diretório `.ai_contracts/`. Nenhum agente opera no "escuro"; toda ação é precedida por uma consulta ao contrato vigente.

### 🔄 Pipeline de Execução:

1.  **Requirement:** Definição da funcionalidade pelo usuário.
2.  **Schema (AGBD):** Geração do DDL em `db_schema.sql`.
3.  **Contract (AGDEV):** Implementação da lógica e exportação do contrato em `api_contracts.json`.
4.  **Interface (AGUX):** Consumo do JSON contratual para montagem da View reativa.
5.  **Audit (AGQA):** Validação final contra o `task_status.md` e logs de erro.

---

## 📂 Arquitetura de Diretórios Padrão

```bash
/
├── .ai_contracts/          # 🤝 A "Mesa de Reunião" (Contratos de Interface)
│   ├── db_schema.sql       # DDL e Estrutura de Dados
│   ├── api_contracts.json  # Contratos de Resposta para o Front-end
│   └── task_status.md      # Roadmap e Status de Validação (QA)
├── app/
│   ├── Services/           # Camada de Lógica (AGDEV)
│   ├── Models/             # Mapeamento e Regras de Negócio (AGBD)
│   └── Integrations/       # Gateway de Pagamentos e APIs Externas (AGMP)
├── public/
│   └── views/              # Interface do Usuário (AGUX)
├── tests/                  # Pentests e Validação de Fluxo (AGQA/AGSEC)
└── README.md               # Documentação Master (AGDOC)
```

---

## ⚙️ Ativação de Projeto (Prompt Inicial)

Para instanciar a arquitetura em um novo repositório, utilize o comando mestre:

> **"Ative a Arquitetura SMA desenvolvida por Jhones Sena. Inicie o diretório .ai_contracts/. Projeto: [NOME DO PROJETO] | Objetivo: [OBJETIVO]. Agentes: Aguardem o db_schema.sql do AGBD para iniciar a cadeia de produção."**

---

## 👨‍💻 Autor e Idealizador

**Jhones Sena** - Especialista em Engenharia de Software, Redes e Inovação Tecnológica.

*Documentação gerada sob a visão técnica da Arquitetura SMA v2.1.*
