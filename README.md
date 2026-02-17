# 🚀 Automação de Service Desk 2.0: Jira + n8n (API Rest v3)

Este projeto apresenta uma solução avançada de automação para o **Jira Service Management**, desenvolvida no **n8n**. O foco principal foi a criação de um robô inteligente que realiza a triagem inicial de chamados, supera limitações de interface via API Rest e garante a conformidade do fluxo de trabalho de forma 100% autônoma.

## 📋 Visão Geral
A automação monitora a fila de chamados em tempo real, executa o primeiro contato com o cliente e move o ticket para a fase de execução automaticamente através de transições de status via API.

### Principais Funcionalidades
* **Triagem Ativa**: Monitoramento cíclico via **Schedule Trigger** configurado para intervalos de 5 minutos.
* **Auto-Response**: Envio imediato de mensagem de boas-vindas personalizada ao solicitante.
* **Gestão de Fluxo via API**: Movimentação técnica de status utilizando o método `POST` e o ID de transição específico `141`.
* **Trava de Segurança (Anti-Loop)**: Implementação de carimbo na descrição (`- comentado_por_dani`) para evitar duplicidade de ações e spam.

## 🛠️ O Desafio Técnico: Solução via HTTP Request
O diferencial deste projeto foi a necessidade de utilizar o nó **HTTP Request**. Durante o desenvolvimento, identificou-se que transições de workflow customizadas no Jira exigiam chamadas diretas à API para garantir a execução correta do status.

**Destaques da Implementação:**
1.  **Mapeamento de JSON**: Identificação do ID de transição correto através do escaneamento do JSON do projeto.
2.  **Configuração de API**: Implementação de headers `Content-Type: application/json` e autenticação segura para comunicação com o endpoint de transições.

## ⛓️ Arquitetura do Workflow
O fluxo de dados percorre 5 etapas críticas:

1.  **Schedule**: Gatilho de ativação temporal.
2.  **Get Issues**: Filtro de busca de chamados "Abertos" via **JQL**.
3.  **Add Comment**: Interação automática no ticket.
4.  **HTTP Request**: Comando técnico de mudança de status via API.
5.  **Update Issue**: Registro final e ativação da trava de persistência.

## 💻 Tecnologias Utilizadas
* **n8n**: Orquestração e lógica de automação.
* **Jira API v3**: Gerenciamento programático de tickets e workflows.
* **JSON & REST API**: Estruturação de dados para integração entre sistemas.
* **GitHub Pages**: Hospedagem da documentação técnica interativa.

---

## 🔗 Documentação Interativa
Confira o guia passo a passo detalhado e a demonstração em vídeo do robô em operação:

👉 [**Acesse a Documentação do Projeto Aqui**](https://dannyrodrygues.github.io/Automacao-Jira---N8N-Atualizacao-v1/)

---
Desenvolvido com muito café ☕ por **Dani** • 2026
