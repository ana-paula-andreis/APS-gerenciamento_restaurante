# Sistema de Gerenciamento de Restaurante

**Disciplina:** Análise e Projeto de Sistemas (APS) — Bacharelado em Ciência da Computação — 2026/2
**Professor:** Mateus de Freitas Invernisi
**Aluno:** [SEU NOME COMPLETO]

## Descrição do sistema

Sistema para gerenciar o fluxo operacional de um restaurante: cadastro de mesas, cardápio, clientes e funcionários; abertura de pedidos por mesa; lançamento de itens; acompanhamento da produção (Pendente → Em Preparo → Pronto → Entregue); e fechamento da conta com taxa de 2% no cartão ou desconto de 5% em dinheiro/Pix, liberando a mesa. Atores: Gerente, Atendente e Cliente. O sistema roda em modo texto, com menu numerado, em Python 3.8+ sem dependências externas. O projeto usa os padrões **State** (status do pedido) e **Strategy** (forma de pagamento).

## Diagrama de classes (modelo de domínio)

![Diagrama de classes — modelo de domínio](img/03-modelo-dominio.png)

## Documentação completa

📄 [**Documentação do Projeto.md**](Documentação%20do%20Projeto.md): escopo, requisitos (RF, RNF, RN), diagrama e documentação dos casos de uso, modelos conceitual e de domínio, máquina de estados, mapa do site e telas, considerações finais e referências.

## Conclusão / Aprendizado

**Dificuldades e como foram resolvidas**

- **Inconsistência entre artefatos.** A RN05 ("a conta só é encerrada com o pedido Entregue") contradizia o fluxo do UC06, que avançava o pedido se necessário. Resolvi reescrevendo a RN05 para dizer que o sistema avança o pedido, na ordem, até Entregue antes de encerrar.
- **Requisitos sem caso de uso.** RF03 (clientes) e RF04 (funcionários) não apareciam em nenhum caso de uso. Criei UC09 e UC10 e montei uma matriz de rastreabilidade RF → UC → classes → telas para conferir que nada ficou de fora.
- **Níveis de abstração.** Separar o modelo conceitual (só entidades e relações) do modelo de domínio (tipos, métodos, multiplicidades) evitou misturar análise e projeto.
- **Protótipo sem interface gráfica.** Como o sistema usa menu numerado, o "mapa do site" virou um mapa de navegação do menu, e as telas são telas de console.

**Principais aprendizados**

- A rastreabilidade ajuda a achar erros de modelagem cedo.
- Regras de negócio bem escritas viram decisões de projeto: a RN03 originou o padrão State e a RN04 o padrão Strategy.
- Escrever os fluxos alternativos dos casos de uso já define a validação de entradas que o código precisa ter.

## Declaração de uso de IA

- **Ferramenta e modelo:** Claude (Anthropic), modelo Claude Sonnet 5.5.
- **Em quais partes:** revisão de coerência entre requisitos, regras de negócio e casos de uso; sugestão dos casos de uso UC09 e UC10 e da nova redação da RN05; geração dos diagramas (Graphviz e Matplotlib) e das telas do protótipo (HTML/CSS e Playwright); redação e organização da documentação.
- **Aprendizado com o uso:** a IA foi útil para achar contradições entre os artefatos e agilizar a produção dos diagramas, mas é preciso conferir cada saída contra os requisitos, porque ela pode produzir modelos que parecem corretos e não estão alinhados ao sistema real. As decisões de escopo e modelagem foram revisadas por mim. [REVISE ESTE TEXTO COM SUAS PRÓPRIAS PALAVRAS ANTES DE ENTREGAR]
