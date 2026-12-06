# Documentação do Projeto — Sistema de Gerenciamento de Restaurante

**Disciplina:** Análise e Projeto de Sistemas (APS) — 2026/2 · **Professor:** Mateus de Freitas Invernisi
**Aluno:** [SEU NOME COMPLETO]

## Sumário

1. [Descrição e delimitação do escopo](#1-descrição-e-delimitação-do-escopo)
2. [Fase de análise](#2-fase-de-análise)
   - 2.1 [Requisitos funcionais](#21-requisitos-funcionais) · 2.2 [Requisitos não funcionais](#22-requisitos-não-funcionais) · 2.3 [Regras de negócio](#23-regras-de-negócio) · 2.4 [Documento de requisitos](#24-documento-de-requisitos)
   - 2.5 [Diagrama de casos de uso](#25-diagrama-de-casos-de-uso) · 2.6 [Documentação dos casos de uso](#26-documentação-dos-casos-de-uso) · 2.7 [Modelo conceitual](#27-diagrama-de-classes--modelo-conceitual)
3. [Fase de projeto](#3-fase-de-projeto)
   - 3.1 [Modelo de domínio](#31-diagrama-de-classes--modelo-de-domínio) · 3.2 [Máquina de estados](#32-segundo-diagrama-uml--máquina-de-estados-do-pedido)
4. [Protótipo do sistema](#4-protótipo-do-sistema)
5. [Considerações finais](#5-considerações-finais)
6. [Referências](#6-referências)

---

## 1. Descrição e delimitação do escopo

### 1.1 Cenário

**Propósito.** O sistema gerencia o fluxo operacional de um restaurante de salão: cadastro de mesas, cardápio, clientes e funcionários; abertura de pedidos por mesa; acompanhamento da produção (Pendente → Em Preparo → Pronto → Entregue); e fechamento da conta com pagamento.

**Contexto de uso.** O sistema roda em um único computador do restaurante, em modo texto, com **menu numerado**, e mantém os dados em memória durante a execução.

**Público-alvo.**

| Ator | Papel |
| --- | --- |
| **Gerente** | Configura o restaurante (mesas, cardápio, funcionários) e acompanha a visão geral. |
| **Atendente** | Opera o salão: cadastra clientes, abre pedidos, lança itens, avança status e fecha contas. |
| **Cliente** | Escolhe a forma de pagamento ao fechar a conta. |

### 1.2 Problema resolvido

Sem controle, o atendimento perde o rastro de quais mesas estão ocupadas, em que etapa está cada pedido e quanto cobrar de cada cliente. O sistema centraliza esse controle, impede abrir dois pedidos na mesma mesa e calcula automaticamente o valor final conforme a forma de pagamento.

### 1.3 Funcionalidades contempladas (dentro do escopo)

Cadastros (mesas, itens, clientes, funcionários); listagem de mesas com status; abertura de pedido; lançamento de itens e cálculo do total; avanço de status; pagamento com taxa (cartão) ou desconto (dinheiro/Pix); liberação da mesa; visão geral.

### 1.4 Fora do escopo

Persistência em banco de dados; interface gráfica ou web; controle de estoque; folha de pagamento; reservas de mesa; emissão de nota fiscal; autenticação de usuários; divisão de conta e gorjeta; cancelamento ou edição de pedidos.

---

## 2. Fase de análise

### 2.1 Requisitos funcionais

| ID | Requisito | Verificação |
| --- | --- | --- |
| RF01 | Cadastrar mesas com número e capacidade. | Mesa aparece na listagem. |
| RF02 | Cadastrar itens do cardápio com nome, preço e categoria. | Item disponível em novos pedidos. |
| RF03 | Cadastrar clientes (nome, CPF, telefone, código). | Cliente armazenado no restaurante. |
| RF04 | Cadastrar funcionários (nome, CPF, telefone, cargo, salário). | Funcionário armazenado. |
| RF05 | Listar mesas com status livre/ocupada. | Status correto de cada mesa. |
| RF06 | Abrir pedido associado a uma mesa livre. | Pedido criado e mesa ocupada. |
| RF07 | Lançar itens do cardápio em um pedido. | Itens adicionados ao pedido. |
| RF08 | Calcular o total do pedido. | Total = soma dos preços. |
| RF09 | Avançar status: Pendente, Em Preparo, Pronto, Entregue. | Cada avanço muda para o estágio seguinte. |
| RF10 | Escolher forma de pagamento (cartão ou dinheiro/Pix). | Duas opções no fechamento. |
| RF11 | Calcular valor final com taxa ou desconto. | Cartão: total × 1,02. Dinheiro/Pix: total × 0,95. |
| RF12 | Liberar a mesa ao fechar a conta. | Mesa volta a livre. |
| RF13 | Exibir visão geral (mesas, ocupação, total de pedidos). | Três dados exibidos. |

### 2.2 Requisitos não funcionais

| ID | Categoria | Requisito |
| --- | --- | --- |
| RNF01 | Desempenho | Operações respondem em até 1 s com até 500 pedidos em memória. |
| RNF02 | Usabilidade | Menu numerado e mensagens de erro claras. |
| RNF03 | Segurança | Dados pessoais (CPF, telefone, salário) só podem ser lidos por propriedades somente leitura e alterados apenas por métodos do próprio objeto (encapsulamento). |
| RNF04 | Manutenibilidade | Pacotes `models`, `core`, `patterns`; State e Strategy permitem novos status e pagamentos sem alterar `Pedido` e `Pagamento`. |
| RNF05 | Portabilidade | Python 3.8+ sem dependências externas. |
| RNF06 | Confiabilidade | Entradas inválidas não encerram o programa. |

### 2.3 Regras de negócio

| ID | Regra |
| --- | --- |
| RN01 | Uma mesa tem no máximo um pedido ativo; mesa ocupada não aceita novo pedido. |
| RN02 | Abrir pedido ocupa a mesa; fechar a conta a libera. |
| RN03 | Todo pedido nasce Pendente e avança só na ordem Pendente, Em Preparo, Pronto, Entregue. |
| RN04 | Cartão: +2% sobre o total. Dinheiro/Pix: −5%. |
| RN05 | A conta só é encerrada com o pedido Entregue. Se o pedido ainda não estiver Entregue ao fechar a conta, o sistema o avança, estágio por estágio e respeitando a RN03, até Entregue antes de encerrar. |

### 2.4 Documento de requisitos

#### 2.4.1 Introdução

Este documento especifica os requisitos do Sistema de Gerenciamento de Restaurante, cujo escopo está na seção 1. Os requisitos aqui são a base dos casos de uso (2.6), do modelo de classes (2.7 e 3.1) e do protótipo (4).

#### 2.4.2 Matriz de rastreabilidade

| Requisito / Regra | Caso(s) de uso | Classe(s) principal(is) | Tela(s) |
| --- | --- | --- | --- |
| RF01 | UC01 | `Restaurante`, `Mesa` | T02 |
| RF02 | UC02 | `Restaurante`, `ItemCardapio` | T03 |
| RF03 | UC09 | `Restaurante`, `Cliente`, `Pessoa` | T04 |
| RF04 | UC10 | `Restaurante`, `Funcionario`, `Pessoa` | T05 |
| RF05 | UC03 | `Restaurante`, `Mesa` | T06 |
| RF06 | UC03 | `Restaurante`, `Pedido`, `Mesa` | T06 |
| RF07 | UC04 | `Pedido`, `ItemCardapio` | T07 |
| RF08 | UC04 | `Pedido` | T07 |
| RF09 | UC05 | `Pedido`, `EstadoPedido` e subclasses | T08 |
| RF10 | UC06 | `Restaurante`, `Pagamento` | T09 |
| RF11 | UC07 | `Pagamento`, `EstrategiaPagamento` e subclasses | T10 |
| RF12 | UC06 | `Mesa`, `Restaurante` | T09 |
| RF13 | UC08 | `Restaurante` | T11 |
| RN01 | UC03 | `Mesa`, `Restaurante` | T06 |
| RN02 | UC03, UC06 | `Mesa`, `Restaurante` | T06, T09 |
| RN03 | UC05 | `EstadoPedido` e subclasses | T08 |
| RN04 | UC07 | `PagamentoCartao`, `PagamentoDinheiroPix` | T10 |
| RN05 | UC06 | `Restaurante`, `Pedido` | T09 |

| RNF | Onde é atendido |
| --- | --- |
| RNF01 | Coleções em memória (`list`) em `Restaurante`. |
| RNF02 | Menu numerado (T01) e mensagens `[ERRO]`/`[AVISO]` em todas as telas. |
| RNF03 | Atributos privados (`_cpf`, `_salario`...) + `property` em `Pessoa`, `Cliente`, `Funcionario`. |
| RNF04 | Pacotes `models`, `core`, `patterns`; padrões State e Strategy. |
| RNF05 | Somente biblioteca padrão do Python 3.8+. |
| RNF06 | Validação com repetição da solicitação nos fluxos alternativos dos UCs. |

---

### 2.5 Diagrama de casos de uso

![Diagrama de casos de uso](img/01-casos-de-uso.png)

*Figura 1 — Atores: Atendente, Cliente e Gerente. UC03 inclui UC04 e UC06 inclui UC07 («include»). UC08 é compartilhado por Gerente e Atendente.*

### 2.6 Documentação dos casos de uso

#### UC01 — Cadastrar Mesa
**Requisitos:** RF01 · **Ator:** Gerente
- **Pré-condição:** sistema iniciado.
- **Fluxo principal:** 1) escolhe "Cadastrar Mesa"; 2) informa número e capacidade; 3) sistema cria a mesa livre; 4) confirma.
- **Alternativo:** 2a) valor não numérico → erro e nova solicitação.
- **Pós-condição:** mesa registrada e livre.

#### UC02 — Cadastrar Item do Cardápio
**Requisitos:** RF02 · **Ator:** Gerente
- **Pré-condição:** sistema iniciado.
- **Fluxo principal:** 1) escolhe "Cadastrar Item"; 2) informa nome, preço e categoria; 3) sistema adiciona ao cardápio; 4) confirma.
- **Alternativo:** 2a) preço inválido → erro e nova solicitação.
- **Pós-condição:** item disponível para pedidos.

#### UC03 — Abrir Pedido
**Requisitos:** RF05, RF06 · **Regras:** RN01, RN02 · **Ator:** Atendente · **Inclui:** UC04
- **Pré-condição:** existe ao menos uma mesa.
- **Fluxo principal:** 1) escolhe "Abrir Pedido"; 2) sistema lista mesas e status; 3) escolhe mesa livre e define o número do pedido; 4) executa UC04; 5) sistema registra o pedido Pendente e ocupa a mesa.
- **Alternativos:** 1a) sem mesas → informa e retorna; 3a) mesa inexistente → erro; 3b) mesa ocupada → erro.
- **Pós-condição:** pedido aberto (Pendente), mesa ocupada.

#### UC04 — Lançar Itens
**Requisitos:** RF07, RF08 · **Ator:** Atendente (acionado pelo UC03, não diretamente)
- **Pré-condição:** pedido em abertura (UC03 em andamento); cardápio com itens.
- **Fluxo principal:** 1) sistema exibe o cardápio indexado; 2) atendente informa índices; 3) sistema adiciona itens e soma o total; 4) exibe o acumulado.
- **Alternativo:** 3a) índice inválido → aviso, item ignorado.
- **Pós-condição:** itens e total registrados.

#### UC05 — Avançar Status do Pedido
**Requisitos:** RF09 · **Regra:** RN03 · **Ator:** Atendente
- **Pré-condição:** existe ao menos um pedido.
- **Fluxo principal:** 1) escolhe "Avançar Status"; 2) sistema lista pedidos e status; 3) informa o número; 4) sistema delega a transição ao estado atual; 5) exibe o novo status.
- **Alternativos:** 3a) pedido não encontrado → erro; 4a) pedido já Entregue → status permanece.
- **Pós-condição:** pedido no estágio seguinte.

#### UC06 — Fechar Conta e Pagar
**Requisitos:** RF10, RF12 · **Regras:** RN02, RN05 · **Atores:** Atendente e Cliente · **Inclui:** UC07
- **Pré-condição:** pedido ativo com mesa ocupada.
- **Fluxo principal:** 1) escolhe "Fechar Conta"; 2) sistema lista pedidos ativos com subtotal; 3) seleciona o pedido; 4) cliente escolhe a forma de pagamento; 5) executa UC07; 6) se o pedido não estiver Entregue, o sistema o avança até Entregue (RN05); 7) libera a mesa e confirma.
- **Alternativos:** 2a) sem pedidos ativos → informa e retorna; 4a) forma inválida → operação cancelada.
- **Pós-condição:** pagamento Pago, pedido Entregue, mesa livre.

#### UC07 — Aplicar Taxa ou Desconto
**Requisitos:** RF11 · **Regra:** RN04 · **Ator:** Sistema (acionado pelo UC06)
- **Pré-condição:** forma de pagamento escolhida.
- **Fluxo principal:** 1) seleciona a estratégia; 2) calcula o valor final; 3) exibe o valor.
- **Pós-condição:** valor final calculado, pagamento Pago.

#### UC08 — Consultar Visão Geral
**Requisitos:** RF13 · **Atores:** Gerente e Atendente
- **Pré-condição:** sistema iniciado.
- **Fluxo principal:** 1) escolhe "Visão Geral"; 2) sistema exibe mesas, ocupação e total de pedidos.
- **Alternativo:** 2a) sem mesas → contagem zero.
- **Pós-condição:** nenhuma alteração de dados.

#### UC09 — Cadastrar Cliente
**Requisitos:** RF03 · **Ator:** Atendente
- **Pré-condição:** sistema iniciado.
- **Fluxo principal:** 1) escolhe "Cadastrar Cliente"; 2) informa nome, CPF, telefone e código; 3) sistema armazena o cliente; 4) confirma.
- **Alternativo:** 2a) campo obrigatório vazio → erro e nova solicitação.
- **Pós-condição:** cliente armazenado no restaurante.

#### UC10 — Cadastrar Funcionário
**Requisitos:** RF04 · **Ator:** Gerente
- **Pré-condição:** sistema iniciado.
- **Fluxo principal:** 1) escolhe "Cadastrar Funcionário"; 2) informa nome, CPF, telefone, cargo e salário; 3) sistema armazena o funcionário; 4) confirma.
- **Alternativo:** 2a) salário não numérico ou campo vazio → erro e nova solicitação.
- **Pós-condição:** funcionário armazenado.

### 2.7 Diagrama de classes — modelo conceitual

![Modelo conceitual](img/02-modelo-conceitual.png)

*Figura 2 — Entidades do domínio e relacionamentos, sem atributos nem métodos. `Pessoa` é abstrata e generaliza `Cliente` e `Funcionario`.*

| Entidade | Casos de uso que a manipulam |
| --- | --- |
| Restaurante | todos (contêiner das demais entidades) |
| Mesa | UC01, UC03, UC06, UC08 |
| Item do Cardápio | UC02, UC04 |
| Pedido | UC03, UC04, UC05, UC06, UC08 |
| Pagamento | UC06, UC07 |
| Cliente | UC09 |
| Funcionário | UC10 |

---

## 3. Fase de projeto

### 3.1 Diagrama de classes — modelo de domínio

![Modelo de domínio](img/03-modelo-dominio.png)

*Figura 3 — Atributos com tipos, métodos relevantes, multiplicidades e navegabilidade (setas abertas). Losango preenchido: composição; losango vazio: agregação; triângulo vazio: generalização. Cores indicam pacotes/padrões: laranja = `core`; azul = `models`; verde = State (`patterns`); vermelho = Strategy (`patterns`).*

**Decisões de projeto**

- **State (RF09, RN03):** `Pedido` delega `avancar_status()` ao `EstadoPedido` atual; cada estado conhece apenas o seguinte (`EstadoEntregue` permanece em si mesmo). Novos status não alteram `Pedido` (RNF04).
- **Strategy (RF11, RN04):** `Pagamento` delega o cálculo a `EstrategiaPagamento`: `PagamentoCartao` (× 1,02) e `PagamentoDinheiroPix` (× 0,95). Novas formas de pagamento não alteram `Pagamento` (RNF04).
- **Encapsulamento (RNF03):** atributos privados com `property` somente leitura.
- **`Restaurante`** (pacote `core`) é a fachada das operações dos casos de uso e guarda as coleções em memória.
- **Navegabilidade:** `Pedido` conhece `Mesa`, `ItemCardapio` e seu estado; `Mesa` não conhece `Pedido` (a RN01 é verificada por `Restaurante` e por `Mesa.esta_livre()`).

**Rastreabilidade UC → métodos**

| Caso de uso | Métodos |
| --- | --- |
| UC01 | `Restaurante.cadastrar_mesa()` |
| UC02 | `Restaurante.cadastrar_item()` |
| UC03 | `Restaurante.listar_mesas()`, `Restaurante.abrir_pedido()`, `Mesa.esta_livre()`, `Mesa.ocupar()` |
| UC04 | `Pedido.adicionar_item()`, `Pedido.calcular_total()` |
| UC05 | `Restaurante.avancar_status()`, `Pedido.avancar_status()`, `EstadoPedido.avancar()` |
| UC06 | `Restaurante.fechar_conta()`, `Mesa.liberar()` |
| UC07 | `Pagamento.processar()`, `EstrategiaPagamento.calcular()` |
| UC08 | `Restaurante.visao_geral()` |
| UC09 | `Restaurante.cadastrar_cliente()` |
| UC10 | `Restaurante.cadastrar_funcionario()` |

### 3.2 Segundo diagrama UML — máquina de estados do Pedido

![Máquina de estados do Pedido](img/04-maquina-de-estados.png)

*Figura 4 — Estados e transições do `Pedido`. Notação: `evento [guarda] / ação`.*

**Justificativa.** O ciclo de vida do pedido é o comportamento mais crítico do sistema (RF09, RN03, RN05). A máquina de estados mostra a ordem obrigatória das transições, o estado final `Entregue` (em que `avancar_status()` não altera nada, UC05 fluxo 4a) e o momento em que a mesa é ocupada (abertura, RN02) e liberada (fechamento, RF12). Ela corresponde diretamente ao padrão State do modelo de domínio.

---

## 4. Protótipo do sistema

O sistema funciona em modo texto com menu numerado (RNF02). Por isso, o protótipo apresenta o **mapa de navegação** do menu e as **telas de console**, uma para cada caso de uso (UC07 e UC04 aparecem como telas incluídas por UC06 e UC03).

### 4.1 Mapa do site (estrutura de navegação)

![Mapa de navegação](img/05-mapa-do-site.png)

*Figura 5 — Do Menu Principal (T01) o usuário acessa cada operação. T07 e T10 são acessadas automaticamente dentro de T06 e T09 («include»).*

### 4.2 Telas

| Tela | Caso de uso | Requisitos |
| --- | --- | --- |
| T01 Menu Principal | todos (ponto de entrada) | RNF02 |
| T02 Cadastrar Mesa | UC01 | RF01 |
| T03 Cadastrar Item | UC02 | RF02 |
| T04 Cadastrar Cliente | UC09 | RF03 |
| T05 Cadastrar Funcionário | UC10 | RF04 |
| T06 Abrir Pedido | UC03 | RF05, RF06, RN01, RN02 |
| T07 Lançar Itens | UC04 | RF07, RF08 |
| T08 Avançar Status | UC05 | RF09, RN03 |
| T09 Fechar Conta e Pagar | UC06 | RF10, RF12, RN05 |
| T10 Resumo do Pagamento | UC07 | RF11, RN04 |
| T11 Visão Geral | UC08 | RF13 |

**T01 — Menu Principal.** Lista as opções numeradas e encerra com 0. Opções inválidas exibem erro e repetem o menu (RNF06).
![T01](img/T01-menu-principal.png)

**T02 — Cadastrar Mesa (UC01).** Solicita número e capacidade; mostra o erro do fluxo 2a para valor não numérico e confirma a mesa livre.
![T02](img/T02-cadastrar-mesa.png)

**T03 — Cadastrar Item (UC02).** Solicita nome, preço e categoria; mostra o erro de preço inválido (fluxo 2a).
![T03](img/T03-cadastrar-item.png)

**T04 — Cadastrar Cliente (UC09).** Solicita nome, CPF, telefone e código e confirma o armazenamento.
![T04](img/T04-cadastrar-cliente.png)

**T05 — Cadastrar Funcionário (UC10).** Solicita nome, CPF, telefone, cargo e salário.
![T05](img/T05-cadastrar-funcionario.png)

**T06 — Abrir Pedido (UC03).** Lista as mesas com status (RF05), recusa mesa ocupada (fluxo 3b), pede o número do pedido, chama T07 e confirma Pendente com mesa ocupada.
![T06](img/T06-abrir-pedido.png)

**T07 — Lançar Itens (UC04).** Exibe o cardápio indexado, recebe os índices, ignora índices inválidos com aviso (fluxo 3a) e mostra o acumulado e o total.
![T07](img/T07-lancar-itens.png)

**T08 — Avançar Status (UC05).** Lista pedidos e status; avança um estágio; informa quando o pedido já está Entregue (4a) ou não existe (3a).
![T08](img/T08-avancar-status.png)

**T09 — Fechar Conta e Pagar (UC06).** Lista pedidos ativos com subtotal, oferece as duas formas de pagamento, chama T10 e libera a mesa.
![T09](img/T09-fechar-conta.png)

**T10 — Resumo do Pagamento (UC07).** Mostra subtotal, taxa ou desconto aplicado e valor final, com status Pago.
![T10](img/T10-resumo-pagamento.png)

**T11 — Visão Geral (UC08).** Exibe total de mesas, ocupadas, livres e total de pedidos, sem alterar dados.
![T11](img/T11-visao-geral.png)

---

## 5. Considerações finais

### 5.1 Principais desafios

- **Manter os artefatos coerentes entre si.** Ao cruzar requisitos, casos de uso e classes, apareceram inconsistências: a RN05 contradizia o fluxo do UC06, e os requisitos RF03 e RF04 não tinham caso de uso. Foi preciso reescrever a RN05 e criar UC09 e UC10.
- **Escolher a granularidade dos casos de uso.** Decidir que "Lançar Itens" e "Aplicar Taxa ou Desconto" seriam casos incluídos (UC04 e UC07), e não passos soltos dos fluxos principais, exigiu distinguir comportamento reutilizável de simples passo.
- **Modelar sem acoplar ao código.** O modelo conceitual não deveria trazer detalhes de implementação, enquanto o de domínio já precisa deles; separar os dois evitou misturar níveis de abstração.
- **Prototipar um sistema em modo texto.** Sem interface gráfica, foi preciso adaptar a ideia de "mapa do site" para um mapa de navegação do menu numerado.

### 5.2 Aprendizados da integração entre análise e projeto

- Cada requisito deve ter dono: a matriz de rastreabilidade (RF → UC → classes → telas) revela requisitos órfãos e classes sem motivo.
- As regras de negócio guiam o projeto: RN03 virou o padrão State e RN04 virou o padrão Strategy, o que cumpre o RNF04.
- Verificar os fluxos alternativos dos casos de uso antecipa a validação de entradas (RNF06) antes de programar.

### 5.3 Melhorias futuras

- Persistência dos dados (arquivo ou banco), pois hoje tudo é perdido ao encerrar.
- Interface gráfica ou web, com perfis de acesso (Gerente e Atendente) e autenticação.
- Associar o pedido a um cliente e a um funcionário responsável, o que dá uso aos cadastros RF03 e RF04, hoje isolados.
- Cancelamento e edição de pedidos, divisão de conta, gorjeta e novas formas de pagamento (basta uma nova `EstrategiaPagamento`).
- Relatórios de vendas por período e por item, e controle de estoque.

---

## 6. Referências

**Bibliografia e fontes**

- BOOCH, G.; RUMBAUGH, J.; JACOBSON, I. *UML: guia do usuário*. 2. ed. Rio de Janeiro: Elsevier, 2012.
- FOWLER, M. *UML essencial*. 3. ed. Porto Alegre: Bookman, 2005.
- GAMMA, E.; HELM, R.; JOHNSON, R.; VLISSIDES, J. *Padrões de projeto: soluções reutilizáveis de software orientado a objetos*. Porto Alegre: Bookman, 2000. (State e Strategy)
- LARMAN, C. *Utilizando UML e padrões*. 3. ed. Porto Alegre: Bookman, 2007.
- SOMMERVILLE, I. *Engenharia de software*. 10. ed. São Paulo: Pearson, 2018.
- OMG. *Unified Modeling Language (UML) Specification*. Disponível em: <https://www.omg.org/spec/UML>.
- Material e enunciado da disciplina APS 2026/2 (Prof. Mateus de Freitas Invernisi).

**Ferramentas**

- **Diagramas:** Graphviz (DOT) para os diagramas de classes (conceitual e domínio), máquina de estados e mapa de navegação; Matplotlib (Python) para o diagrama de casos de uso.
- **Protótipo:** telas de console desenhadas em HTML/CSS e capturadas com Playwright/Chromium.

**Declaração de uso de inteligência artificial**

Foi usado o **Claude (Anthropic), modelo Claude Sonnet 5.5**, como apoio nestas etapas: revisão de coerência entre requisitos, regras e casos de uso; proposta dos casos de uso UC09 e UC10 e da redação da RN05; geração do código dos diagramas e das telas; e redação e organização desta documentação. As decisões finais de escopo e modelagem foram revisadas pelo aluno. Detalhes do aprendizado estão no `README.md`.
