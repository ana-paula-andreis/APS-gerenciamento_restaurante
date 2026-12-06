# Sistema de Gerenciamento de Restaurante

**Disciplina:** Análise e Projeto de Sistemas (APS) — Bacharelado em Ciência da Computação — 2026/2

**Professor:** Mateus de Freitas Invernisi

**Aluno:** Ana Paula de Oliveira Andreis

## Descrição do sistema

Sistema para gerenciar o fluxo operacional de um restaurante: cadastro de mesas, cardápio, clientes e funcionários; abertura de pedidos por mesa; lançamento de itens; acompanhamento da produção (Pendente → Em Preparo → Pronto → Entregue); e fechamento da conta com taxa de 2% no cartão ou desconto de 5% em dinheiro/Pix, liberando a mesa. Atores: Gerente, Atendente e Cliente. O sistema roda em modo texto, com menu numerado, em Python 3.8+ sem dependências externas. O projeto usa os padrões **State** (status do pedido) e **Strategy** (forma de pagamento).

## Diagrama de classes (modelo de domínio)

![Diagrama de classes — modelo de domínio](img/03-modelo-dominio.png)

## Documentação completa

📄 [**DocumentacaoProjeto.md**](DocumentacaoProjeto.md): escopo, requisitos (RF, RNF, RN), diagrama e documentação dos casos de uso, modelos conceitual e de domínio, máquina de estados, mapa do site e telas, considerações finais e referências.

**Principais aprendizados**

- A rastreabilidade ajuda a achar erros de modelagem cedo.
- Regras de negócio bem escritas viram decisões de projeto: a RN03 originou o padrão State e a RN04 o padrão Strategy.
- Escrever os fluxos alternativos dos casos de uso já define a validação de entradas que o código precisa ter.

## Declaração de uso de IA

- **Ferramenta e modelo:** Claude
- **Em quais partes:** revisão de regras de negócio e casos de uso; redação e organização da documentação. As decisões de escopo e modelagem foram feitas por mim e revisadas pela IA.
