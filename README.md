# 🛡️ DIO Agent – Especialização em Cibersegurança (AppSec & Análise de Vulnerabilidades)

> ⚠️ **Aviso Ético:** Este projeto foi desenvolvido estritamente para fins educacionais em ambiente de laboratório controlado, como parte da formação em Cibersegurança da **DIO (Digital Innovation One)**. As técnicas e roteiros configurados neste agente seguem princípios estritamente defensivos.

---

## 🎯 Sobre a Especialização e Por Que Ela Foi Criada

O **DIO Agent** original atua como um mentor geral de estudos. Neste projeto, ele foi evoluído para operar como um **Mentor e Analista de Cibersegurança (AppSec e Infraestrutura)**.

Em vez de entregar comandos prontos ou gerar *exploits*, o agente foi instruído via engenharia de contexto (arquivos Markdown estruturados) a agir como um profissional de segurança: **validar autorização e escopo primeiro**, coletar o contexto do ambiente, avaliar **Impacto, Probabilidade e Severidade**, mapear técnicas no **MITRE ATT&CK** e orientar correções seguras.

---

## 📂 Arquivos Criados e Alterados

Para especializar o agente sem treinar nenhum modelo, foram criados e atualizados os seguintes arquivos no repositório:

* **`skills/vulnerability-analysis/SKILL.md` e `README.md`:** Nova habilidade (*skill*) contendo o frontmatter (`name` e `description`) e o roteiro defensivo passo a passo para análise de vulnerabilidades.
* **`agent/knowledge/security-basics.md`:** Base de conhecimento fundamental contendo os conceitos de *Vulnerabilidade, Ameaça e Risco*, a *Tríade CID (Confidencialidade, Integridade e Disponibilidade)* e boas práticas de codificação segura.
* **`agent/persona.md`:** Atualização da personalidade do agente para adotar postura consultiva, ética e defensiva em cenários de segurança.
* **`AGENTS.md`:** Registro da skill `vulnerability-analysis` na tabela de roteamento principal do agente.
* **`app.py`:** Aplicação Python de laboratório utilizada nos testes práticos de identificação e mitigação de *SQL Injection*.

---

## ⭐ Melhoria Implementada

Além de reproduzir o fluxo base de análise e perguntas de contexto, implementei como melhoria a **padronização obrigatória do relatório de saída** dentro do `SKILL.md`. Toda avaliação técnica passa a seguir uma estrutura consistente para facilitar a comparação de riscos:
* **Impacto** (na Tríade CID)
* **Probabilidade** (condicionada à exposição e configuração)
* **Severidade** (classificação de criticidade)
* **Mapeamento MITRE ATT&CK** (quando aplicável ao contexto)
* **Plano de Mitigação Priorizado**

---

## 🚀 Como Rodar o Agente no Harness (Hermes)

1. Clone este repositório e acesse a pasta raiz do projeto (onde está o `AGENTS.md`):
   ```bash
   git clone https://github.com/Reummy/dio-agent-cybersecurity.git
   cd dio-agent-cybersecurity
   ```
2. Com o **Hermes** instalado no ambiente, inicie o agente dentro do diretório do projeto:
   ```bash
   hermes
   ```
3. Converse naturalmente descrevendo um código para revisão ou um cenário de infraestrutura.

---

## 🔬 Evidências dos Testes em Laboratório

### 1. Análise de Código Vulnerável (`app.py` – SQL Injection)
Identificação da concatenação direta de entradas na consulta SQL, explicação do risco de exploração, mapeamento contextual no **MITRE ATT&CK (T1190)** e orientação para uso de *placeholders*.

![Análise App Vulnerável](images/01-analise-app-vulneravel.png)

### 2. Correção e Validação (Consulta Parametrizada)
Após substituir a query dinâmica por parâmetros preparados (`?`), o agente reavaliou o `app.py` e validou a mitigação da falha.

![Validação App Corrigido](images/02-validacao-app-corrigido.png)

### 3. Ativação da Skill: Perguntas de Escopo e Contexto
Ao apresentar um cenário aberto de servidor Ubuntu exposto na internet, o agente bloqueia sugestões imediatas e solicita confirmação de autorização e escopo antes de agir.

![Teste Skill Contexto](images/03-teste-skill-contexto.png)

### 4. Saída Padronizada de Análise de Risco
Demonstração da melhoria implementada: avaliação estruturada contendo Impacto, Probabilidade, Severidade, MITRE ATT&CK e Mitigação priorizada.

![Análise Padronizada](images/04-analise-padronizada-risco.png)

