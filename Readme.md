# 🛡️ GuardAI — Agente Inteligente para Cibersegurança e Análise de Vulnerabilidades

## 📌 Sobre o Projeto

O **GuardAI** é uma especialização do DIO Agent voltada para Cibersegurança e Análise de Vulnerabilidades.

O projeto tem como objetivo transformar um agente de inteligência artificial em um assistente especializado em segurança da informação, capaz de analisar cenários, identificar vulnerabilidades, avaliar riscos e orientar a implementação de medidas corretivas.

A especialização é realizada por meio de arquivos Markdown que definem conhecimentos, instruções, habilidades e a personalidade do agente, sem necessidade de treinamento de um novo modelo de inteligência artificial.

O projeto faz parte de um desafio educacional da DIO, utilizando como base o repositório oficial:

https://github.com/digitalinnovationone/dio-agent

---

## 🎯 Objetivos

- Desenvolver um agente especializado em segurança da informação.
- Identificar e analisar vulnerabilidades em aplicações e infraestruturas.
- Compreender ameaças e possíveis impactos de segurança.
- Avaliar riscos considerando impacto e probabilidade.
- Classificar vulnerabilidades por nível de severidade.
- Recomendar correções seguindo boas práticas de segurança.
- Aplicar conceitos de AppSec e DevSecOps.
- Utilizar o agente como ferramenta de aprendizado em cibersegurança.

---

## 🧠 1. Especialização do GuardAI

O GuardAI será orientado a trabalhar como um assistente de segurança defensiva.

Diferentemente de um assistente convencional, sua abordagem deverá priorizar a investigação e a compreensão do contexto antes de apresentar recomendações.

Suas principais responsabilidades serão:

**Análise de vulnerabilidades:** identificar falhas em códigos, aplicações e configurações.

**Avaliação de riscos:** analisar a probabilidade de exploração e o impacto potencial de cada vulnerabilidade.

**Classificação de severidade:** organizar os problemas encontrados de acordo com sua criticidade.

**Orientação corretiva:** apresentar soluções técnicas e explicar como elas mitigam os riscos identificados.

**Conscientização:** explicar conceitos de segurança e ajudar o usuário a compreender os problemas encontrados.

---

## 🔍 2. Skill: Vulnerability Analysis

Será desenvolvida uma habilidade chamada `vulnerability-analysis`, responsável por orientar o processo de análise de vulnerabilidades.

A skill deverá seguir um fluxo estruturado:

1. Compreender o cenário apresentado pelo usuário.
2. Solicitar informações adicionais quando necessário.
3. Identificar possíveis vulnerabilidades.
4. Explicar como a falha pode ser explorada, dentro de um contexto autorizado.
5. Avaliar impacto e probabilidade.
6. Determinar o nível de severidade.
7. Recomendar medidas de mitigação.
8. Validar se a correção resolve o problema identificado.

O objetivo é garantir que as análises sejam consistentes, compreensíveis e orientadas à prevenção.

---

## 📚 3. Base de Conhecimento

O arquivo `security-basics.md` será responsável por fornecer conhecimentos fundamentais ao agente.

Entre os assuntos abordados estarão:

### Vulnerabilidade

Uma fraqueza em um sistema, aplicação ou processo que pode ser explorada e comprometer sua segurança.

### Ameaça

Qualquer circunstância, agente ou evento capaz de causar danos a um ativo ou sistema.

### Risco

Combinação entre a possibilidade de ocorrência de um evento de segurança e suas consequências.

### Tríade CIA

A segurança da informação é fundamentada em três princípios:

- **Confidencialidade:** garantir que informações sejam acessadas apenas por pessoas autorizadas.
- **Integridade:** assegurar que os dados não sejam modificados indevidamente.
- **Disponibilidade:** garantir que sistemas e informações estejam acessíveis quando necessário.

### Boas práticas

- Utilizar autenticação segura.
- Implementar controle de acesso.
- Validar entradas fornecidas pelos usuários.
- Utilizar consultas parametrizadas em bancos de dados.
- Manter dependências atualizadas.
- Aplicar o princípio do menor privilégio.
- Realizar backups periódicos.
- Monitorar eventos e atividades suspeitas.

---

## 🛠️ 4. Estrutura do Projeto

A estrutura planejada para o repositório é:

```text
guardai-cybersecurity-agent/
│
├── README.md
│
├── AGENTS.md
│
├── agent/
│   ├── persona.md
│   │
│   └── knowledge/
│       └── security-basics.md
│
├── skills/
│   └── vulnerability-analysis/
│       ├── SKILL.md
│       └── README.md
│
├── app.py
│
└── images/
    ├── vulnerability-analysis.png
    ├── sql-injection-fix.png
    └── guardai-context.png
```

*Observação: esta é a estrutura planejada. Os arquivos serão adicionados conforme o desenvolvimento e a configuração do DIO Agent.*

---

## 🧪 5. Experimentos e Validação

O projeto utilizará aplicações próprias de laboratório para testar a capacidade de análise do GuardAI.

### Experimento 1 — SQL Injection

Será desenvolvido um exemplo de aplicação Python contendo uma implementação vulnerável de autenticação com banco de dados.

O objetivo será verificar se o agente consegue:

- Identificar a vulnerabilidade SQL Injection.
- Explicar a origem da falha.
- Avaliar os riscos envolvidos.
- Relacionar a técnica ao MITRE ATT&CK quando aplicável.
- Recomendar uma implementação segura utilizando consultas parametrizadas.

### Experimento 2 — Validação da Correção

Após a correção do código, o agente será solicitado a realizar uma nova análise.

O objetivo será verificar se consegue reconhecer que a vulnerabilidade foi mitigada e explicar quais mudanças contribuíram para isso.

### Experimento 3 — Análise de Infraestrutura

Será apresentado um cenário hipotético de um servidor Ubuntu de laboratório exposto à internet.

O GuardAI deverá solicitar informações sobre o ambiente antes de recomendar comandos ou procedimentos.

Essa etapa permitirá avaliar se o agente compreende a importância do contexto antes de realizar uma análise de segurança.

---

## 📊 6. Formato das Análises

Para padronizar os resultados, o GuardAI deverá apresentar suas avaliações utilizando os seguintes critérios:

| Critério | Descrição |
|---|---|
| Vulnerabilidade | Falha identificada |
| Ativo afetado | Sistema ou componente comprometido |
| Impacto | Consequências potenciais |
| Probabilidade | Possibilidade de exploração |
| Severidade | Classificação geral do risco |
| Evidências | Elementos que justificam a análise |
| Mitigação | Medidas recomendadas |
| Validação | Resultado após a correção |

A classificação deverá considerar o contexto e as evidências disponíveis, evitando conclusões sem fundamentação.

---

## 🔐 7. Segurança e Limitações

O GuardAI será desenvolvido com foco em segurança defensiva e aprendizado.

Os testes deverão ser realizados exclusivamente em aplicações, servidores e ambientes próprios ou com autorização explícita.

O agente deverá evitar recomendações de comandos destrutivos sem compreender o ambiente e os possíveis impactos.

Também deverá reconhecer quando não possui informações suficientes para confirmar uma vulnerabilidade, solicitando esclarecimentos em vez de apresentar suposições como fatos.

---

## 🚀 8. Como Executar

O projeto utiliza o DIO Agent como base e o Hermes como ambiente de execução.

Após configurar os pré-requisitos seguindo a documentação oficial:

1. Clone o repositório:

```bash
git clone https://github.com/digitalinnovationone/dio-agent.git
```

2. Entre na pasta do projeto:

```bash
cd dio-agent
```

3. Adicione os arquivos de especialização do GuardAI à estrutura do agente.

4. Configure o ambiente Hermes conforme a documentação oficial do projeto.

5. Execute o Hermes a partir do terminal aberto na pasta do projeto.

6. Apresente cenários de segurança ao agente e avalie suas respostas.

**Importante:** os comandos de instalação e configuração do Hermes deverão seguir a documentação oficial, pois dependem da versão e do ambiente utilizado.

---

## 📈 9. Melhorias Futuras

Algumas melhorias planejadas para o GuardAI:

- Criar uma skill especializada em testes de segurança.
- Desenvolver uma skill para criação de trilhas de estudos em cibersegurança.
- Incorporar referências do OWASP Top 10.
- Utilizar o CVSS como referência complementar para avaliação de severidade.
- Melhorar a padronização dos relatórios.
- Integrar a análise de segurança ao fluxo de desenvolvimento DevSecOps.

---

## 📖 10. Aprendizados Esperados

Este projeto busca demonstrar como arquivos de conhecimento, instruções e personas podem especializar um agente de inteligência artificial para uma área técnica específica.

Além disso, pretende aprofundar conhecimentos sobre:

- Segurança da informação.
- Análise de vulnerabilidades.
- Desenvolvimento seguro com Python.
- SQL Injection e prevenção.
- OWASP e MITRE ATT&CK.
- Engenharia de prompts e especialização de agentes.
- Avaliação e mitigação de riscos.

---

## ⚠️ Aviso

Este projeto possui finalidade exclusivamente educacional e defensiva.

Todas as análises e experimentações devem ocorrer em ambientes controlados e autorizados.

