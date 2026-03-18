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
## 4. Gestão de Requisitos e Organização (Jira)

O trabalho foi mapeado no Jira através da seguinte estrutura, refletindo as entregas do nosso backlog:
* **Épicos e Planejamento:** Definem as fases iniciais e grandes módulos do sistema (ex: Criação do repositório `G16-1`, Definição de tecnologias `G16-2` e Escopo `G16-3`).
* **User Stories:** Requisitos descritos sob a ótica do usuário final para compor o Product Backlog. Exemplos implementados:
  * `G16-5`: Registro de novos produtos.
  * `G16-7`: Lançamento de entrada de mercadorias.
  * `G16-8`: Lançamento de saída de mercadorias.
  * `G16-9`: Controle de fornecedores.
* **Tasks:** Tarefas técnicas, administrativas ou de infraestrutura (ex: Separação de responsabilidades `G16-26`).

### Ciclo de Vida e Integração (Fluxo de Trabalho)
O fluxo do nosso quadro Kanban foi definido para refletir o ciclo de desenvolvimento da equipe:
1. **To Do:** Tarefas planejadas para a Sprint vigente.
2. **In Progress:** Desenvolvimento ativo (código sendo implementado).
3. **Code Review:** Código finalizado e submetido via Pull Request no GitHub, aguardando validação para evitar quebra de integração.
4. **Done:** Funcionalidade validada e integrada na branch `main`.
> **Nota sobre Rastreabilidade:** Os commits realizados no repositório utilizam o ID das tarefas do Jira (ex: `G16-12: Criação da tela de login`), garantindo o vínculo direto entre o código fonte e os requisitos ágeis.

---

## 5. Identidade Visual e Interface

Abaixo, apresentamos as capturas de tela das funcionalidades implementadas, divididas pelos módulos principais da aplicação:

### Cadastro de Produtos
*Interface para inserção de novos itens no estoque, contendo campos diretos para Nome, Quantidade inicial e Preço.*
![Tela de Cadastro](<img width="1557" height="958" alt="image" src="https://github.com/user-attachments/assets/9ba9ee2e-cea9-4b1e-84c0-eb1f206997da" />)

### Consulta de Estoque
*Exibição do inventário completo em formato de tabela (ID, Nome, Quantidade e Preço). Possui funcionalidade integrada de busca por nome e listagem geral.*
![Tela de Consulta](<img width="1556" height="956" alt="image" src="https://github.com/user-attachments/assets/b76b8717-6d5a-4810-b126-5f12fdfff037" />)

### Movimentações: Entrada
*Módulo de Registro de Entrada de Mercadorias (indicador verde). A atualização do estoque é feita buscando o ID do Produto e somando a Quantidade de Entrada.*
![Tela de Entrada](<img width="1557" height="953" alt="image" src="https://github.com/user-attachments/assets/87d005b2-8a6e-4dda-82d8-3e5103608ee5" />)

### Movimentações: Saída
*Módulo de Registro de Saída de Mercadorias (indicador vermelho). Utilizado para vendas ou baixas, subtraindo a Quantidade de Saída diretamente do inventário com base no ID do Produto.*
![Tela de Saída](<img width="1559" height="957" alt="image" src="https://github.com/user-attachments/assets/df08d026-cca8-400d-ac4a-700a291798f3" />)

---
