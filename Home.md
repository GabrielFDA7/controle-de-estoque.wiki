<img width="360" height="360" alt="image" src="https://github.com/user-attachments/assets/c89baa95-4036-49a1-8cc9-ef0b97e866b3"/>

# Sistema de Controle de Estoque (SCE)

**Equipe:** Grupo 16

* **Alexandre Guersoni Dias Resende** 
* **Gabriel Faria de Angelis**
* **Italo Carlos de Paula Gomes**
* **Kaique José Almeida Sena**
* **Raul Gustavo Calvacante Maia**


## Links do Projeto
* **Repositório (GitHub):** [GabrielFDA7/controle-de-estoque](https://github.com/GabrielFDA7/controle-de-estoque)
* **Gestão Ágil (Jira):** [Quadro Kanban - G16](https://pds-20252-g16.atlassian.net/jira/software/projects/G16/summary)

---

## 1. Introdução
O Sistema de Controle de Estoque (SCE) é uma solução de software projetada para automatizar e otimizar a gestão de inventário de empresas e comércios. O sistema foca no monitoramento preciso da entrada e saída de produtos, permitindo um controle rigoroso sobre as quantidades disponíveis e o registro detalhado de fornecedores.

A aplicação visa mitigar problemas comuns na gestão de estoque, como a falta de produtos essenciais para venda ou o excesso de itens parados que geram custos desnecessários, auxiliando gestores na tomada de decisões estratégicas baseadas em dados em tempo real.

## 2. Motivação
A escolha pelo desenvolvimento deste software surgiu da necessidade observada de muitos pequenos e médios empreendimentos que ainda realizam o controle de mercadorias de forma manual ou ineficiente.

Optamos por este tema para aplicar os conceitos de Processo de Desenvolvimento de Software e a metodologia Scrum em um cenário de uso real, onde a organização dos dados e a agilidade nos processos impactam diretamente na saúde financeira do negócio. Além disso, o tema permite explorar uma arquitetura robusta orientada a objetos para lidar com entidades como Produtos, Movimentações e Fornecedores.

---
## 3. Tecnologias Utilizadas

Para atender aos requisitos da disciplina e entregar uma solução funcional e robusta, o projeto foi desenvolvido com as seguintes bases:
* **Linguagem:** **Java**, utilizando fortemente os princípios de Programação Orientada a Objetos (POO) para garantir o encapsulamento e a separação clara entre as regras de negócio e a interface.
* **Interface Gráfica:** Desenvolvida nativamente para desktop, priorizando um design moderno com tema escuro (Dark Mode) e navegação intuitiva por abas.
* **Armazenamento:** Banco de dados estruturado para persistência rápida e segura das informações do inventário.

---
## 4. Processo de Desenvolvimento e Metodologia

Para garantir entregas contínuas e alinhamento com os requisitos da disciplina, o projeto foi guiado pela metodologia **Scrum**, utilizando o **Jira** como ferramenta central de gestão e o **GitHub** para o controle de versão.

### Organização no Jira
O trabalho foi mapeado no Jira através da seguinte estrutura:
* **Épicos:** Definem os grandes módulos do sistema (ex: Módulo de Autenticação, Módulo de Inventário, Módulo de Relatórios).
* **User Stories:** Requisitos descritos sob a ótica do usuário final para compor o Product Backlog.
* **Tasks & Bugs:** Tarefas técnicas de modelagem, infraestrutura e correção de erros levantados durante os testes.

### Ciclo de Vida e Integração (Fluxo de Trabalho)
O fluxo do nosso quadro Kanban foi definido para refletir o ciclo de desenvolvimento da equipe:
1. **To Do:** Tarefas planejadas para a Sprint vigente.
2. **In Progress:** Desenvolvimento ativo (código sendo implementado).
3. **Code Review:** Código finalizado e submetido via Pull Request no GitHub, aguardando validação para evitar quebra de integração.
4. **Done:** Funcionalidade validada e integrada na branch `main`.

> **Nota sobre Rastreabilidade:** Os commits realizados no repositório utilizam o ID das tarefas do Jira (ex: `G16-12: Criação da tela de login`), garantindo o vínculo direto entre o código fonte e os requisitos ágeis.

---

## 5. Identidade Visual e Interface

Abaixo, apresentamos as capturas de tela das principais funcionalidades implementadas conforme o avanço das Sprints:

### Dashboard Principal
*Visão geral do sistema e alertas de estoque.*
![Dashboard Principal](insira-a-url-ou-caminho-da-imagem-aqui)

### Cadastro de Produtos
*Formulários de criação e edição das entidades de produto.*
![Cadastro de Produtos](insira-a-url-ou-caminho-da-imagem-aqui)

### Movimentações
*Registro de fluxo de entrada por fornecedores e saída.*
![Movimentações](insira-a-url-ou-caminho-da-imagem-aqui)

---

