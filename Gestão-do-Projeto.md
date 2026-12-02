## Metodologia

Seguimos a metodologia Scrum, como a professora aplicou na disciplina. Dividimos o projeto em quatro sprints, de 5 a 9 dias cada, e escolhemos um Product Owner e um Scrum Master entre nós.

Escrevemos as funcionalidades do sistema como histórias de usuário, dividimos cada história em tasks e distribuímos as tasks entre nós. Usamos o quadro do Jira para acompanhar o andamento e atualizar a situação de cada task.

Como não conseguíamos nos reunir todos os dias, trocamos as dailies por reuniões online semanais, as weeklys, marcadas de acordo com a agenda de todos. Guardamos o código no GitHub: cada funcionalidade era feita em uma branch própria e, em parte das entregas, entrava na branch principal por meio de um pull request.

## Papéis dos integrantes

Além dos papéis de PO e Scrum Master, cada um de nós ficou responsável por pelo menos uma história:

- João Gabriel Neubern Osório Soares: Scrum Master e responsável pela US02.
- João Vitor Silva Escarpinati: responsável pela US06.
- Melissa Oliveira Nobre: responsável pela US05.
- Otávio Cortes Franco: Product Owner (PO) e responsável pela US03.
- Pedro Henrique Santana de Aragão: responsável pela US01, US07 e US08.
- Yan Braga Melo: responsável pela US04.

## Números do projeto

| Item | Valor |
|---|---|
| Kick-off | 28/10/2026, no início da Sprint 1 |
| Sprints | 4, de 28/10 a 29/11/2026 |
| Histórias | 8 (US01 a US08), somando 45 pontos |
| Tasks | 27, todas concluídas |
| Cerimônias | 3 plannings, 3 reviews, 2 weeklys online e 2 retrospectivas, com a presença de todo o grupo |
| Commits | 19, de 02/11 a 02/12/2026 |
| Pull requests incorporados | 3 |

Os gráficos de burndown abaixo, tirados do Jira, mostram quantos pontos de história faltavam em cada dia da sprint. A Sprint 1 aparece zerada porque foi dedicada à preparação do projeto e não tinha histórias. Nas outras três, a linha fica acima da ideal e cai em degraus perto do fim. Isso acontece porque o Jira só desconta os pontos quando a história inteira é concluída, e nós costumávamos fechar as histórias perto da review. Em algumas sprints, as últimas histórias foram fechadas um ou dois dias depois do fim planejado, mas todas foram entregues.

<p align="center">
  <img src="images/img-07.png" alt="Gráfico de burndown da Sprint 1 no Jira, zerado porque a sprint não tinha histórias." width="624">
  <br>
  <em>Gráfico de burndown da Sprint 1 no Jira, zerado porque a sprint não tinha histórias.</em>
</p>

<p align="center">
  <img src="images/img-08.png" alt="Gráfico de burndown da Sprint 2 no Jira." width="624">
  <br>
  <em>Gráfico de burndown da Sprint 2 no Jira.</em>
</p>

<p align="center">
  <img src="images/img-09.png" alt="Gráfico de burndown da Sprint 3 no Jira." width="624">
  <br>
  <em>Gráfico de burndown da Sprint 3 no Jira.</em>
</p>

<p align="center">
  <img src="images/img-10.png" alt="Gráfico de burndown da Sprint 4 no Jira." width="624">
  <br>
  <em>Gráfico de burndown da Sprint 4 no Jira.</em>
</p>

## Sprints e tasks

Dedicamos a primeira sprint à preparação do projeto e distribuímos as 8 histórias e suas 27 tasks nas três sprints seguintes.

### Sprint 1: 28/10 a 02/11/2026

Escrevemos e organizamos as histórias no backlog, criamos o repositório no GitHub e definimos as linguagens e tecnologias.

### Sprint 2: 04/11 a 11/11/2026

**US01, Cadastro de pacientes, 5 pontos. Responsável: Pedro Henrique Santana de Aragão.**

- Modelagem e criação da tabela/coleção de pacientes
- Configuração de listagem, cadastro e edição de pacientes
- Elaboração e execução de testes unitários para regras de validação cadastral
- Criação dos endpoints da API para CRUD de pacientes com validações

**US02, Anamnese e histórico clínico, 5 pontos. Responsável: João Gabriel Neubern Osório Soares.**

- Modelagem da estrutura de dados de anamnese e alertas clínicos
- Desenvolvimento dos serviços de persistência e atualização da anamnese
- Testes de integração entre dados do paciente e histórico clínico

### Sprint 3: 14/11 a 22/11/2026

**US03, Plano de tratamento em etapas, 8 pontos. Responsável: Otávio Cortes Franco.**

- Modelagem das entidades plano_tratamento e etapa_procedimento (relacionamento 1:N)
- Implementação das rotas de backend para montagem e reordenação de etapas
- Testes unitários de regras de negócio para criação de planos

**US04, Agendamento vinculado a etapas, 8 pontos. Responsável: Yan Braga Melo.**

- Modelagem da tabela de agendamentos com chave estrangeira para etapas
- Construção da regra de negócio para prevenção de choque de horários na API
- Testes de concorrência e integridade de validação de horário

### Sprint 4: 25/11 a 29/11/2026

**US05, Progresso e evolução clínica, 5 pontos. Responsável: Melissa Oliveira Nobre.**

- Implementação da lógica de cálculo dinâmico de progresso do tratamento no backend
- Criação do módulo de anotações clínicas vinculado à conclusão de etapas
- Construção do componente de barra de progresso e timeline clínica na tela do paciente
- Testes de interface e validação do cálculo percentual de progresso

**US06, Pagamentos e parcelas, 8 pontos. Responsável: João Vitor Silva Escarpinati.**

- Modelagem de dados de faturas, condições de pagamento e parcelas
- Criação dos endpoints de geração de parcelamento e liquidação de parcelas
- Desenvolvimento da aba financeira no cadastro do paciente com status de cobrança
- Testes automatizados para cálculos de desconto, arredondamento e verificação de vencimento

**US07, Receitas, atestados e orientações, 3 pontos. Responsável: Pedro Henrique Santana de Aragão.**

- Implementação do serviço de geração de relatórios/documentos em PDF
- Desenvolvimento da interface de seleção de modelos e edição de prescrição
- Testes de formatação e integridade dos dados exportados no PDF

**US08, Alertas de retorno e manutenções, 3 pontos. Responsável: Pedro Henrique Santana de Aragão.**

- Criação de consulta otimizada no banco para filtragem por data da última consulta ativa
- Construção do painel de lembretes e controle de contatos de retorno no frontend
- Testes funcionais dos filtros de recorrência e datas de retorno

### Ajustes finais: 01/12 a 02/12/2026

Depois da review da Sprint 4, fizemos os ajustes finais das histórias US02 a US05. As mudanças entraram na branch main em 02/12/2026.

- US02: destaque das alergias no topo do prontuário
- US03: reordenação e remoção de etapas pela tela e data de criação no cartão do plano
- US04: trava contra agendamentos simultâneos, chave estrangeira para a etapa e bloqueio de ações em consultas canceladas
- US05: correção da repetição de etapas em planos com várias parcelas
- Arquitetura: remoção das dependências circulares entre pacotes e formato único para os erros da API

## Transbordos de tarefas

Algumas tarefas passaram de uma sprint para a seguinte, o que é comum em projetos ágeis. Em parte, isso veio de uma decisão nossa: entregar primeiro o backend de cada história e deixar as telas para o final, quando a base do sistema já estivesse estável. Por isso, as telas da US02, US03 e US04 foram concluídas na última sprint.

A US03 também teve um imprevisto. Começamos na Sprint 2, mas um problema no banco de dados nos obrigou a pausar a história. Depois de corrigir o problema, terminamos a US03 na Sprint 3. Esse atraso aparece no burndown da Sprint 2.

Esses transbordos não comprometeram a entrega. Eles mostram que ajustamos o plano conforme o projeto avançava, como o Scrum prevê.

## Backlog inicial e final

O backlog inicial reunia as oito histórias do projeto, cadastradas no Jira durante a Sprint 1. Ao final da Sprint 4, todas tinham sido entregues e o backlog ficou vazio, ou seja, tudo o que planejamos no início foi executado.

<p align="center">
  <img src="images/img-11.png" alt="Backlog inicial no Jira, durante a Sprint 1, com as oito histórias (US01 a US08) a fazer." width="551">
  <br>
  <em>Backlog inicial no Jira, durante a Sprint 1, com as oito histórias (US01 a US08) a fazer.</em>
</p>

<p align="center">
  <img src="images/img-12.png" alt="Backlog final no Jira, vazio após a entrega de todas as histórias." width="624">
  <br>
  <em>Backlog final no Jira, vazio após a entrega de todas as histórias.</em>
</p>

---

← [[Requisitos|Requisitos]] · [[Análise e Projeto do Software|Análise-e-Projeto-do-Software]] →
