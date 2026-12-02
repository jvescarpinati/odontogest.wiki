## Histórias do projeto

### US01: Cadastro de pacientes com dados pessoais e de contato

Como dentista ou recepcionista do consultório, eu quero cadastrar e atualizar dados cadastrais dos pacientes (nome, CPF, data de nascimento, telefone, e-mail e endereço), para que eu possa centralizar os dados de identificação e contato sem depender de fichas de papel.

- O sistema deve validar o formato do CPF e impedir cadastros duplicados com o mesmo CPF.
- Campos obrigatórios: Nome completo, CPF, Data de nascimento e Telefone.
- Deve permitir a edição de todos os dados cadastrais a qualquer momento.
- Deve permitir a busca rápida de pacientes cadastrados por nome ou CPF.

Entregue: sim.

### US02: Registro de anamnese e histórico clínico do paciente

Como dentista, eu quero registrar e consultar a anamnese do paciente com alergias, doenças crônicas e histórico médico, para que eu tenha alertas clínicos imediatos antes de prescrever remédios ou realizar procedimentos invasivos.

- A ficha de histórico clínico deve estar vinculada ao registro único do paciente.
- Deve possuir seções dedicadas para: alergias medicamentosas, condições preexistentes (diabetes, hipertensão) e medicamentos de uso contínuo.
- Alergias e alertas graves devem ser sinalizados com destaque visual no topo do prontuário.
- Toda alteração clínica deve registrar a data e hora da última modificação.

Entregue: sim. As alergias e os alertas graves aparecem em destaque no topo do prontuário. O destaque das alergias foi incluído nos ajustes finais.

### US03: Criação e estruturação de plano de tratamento em etapas

Como dentista, eu quero cadastrar planos de tratamento divididos em etapas e procedimentos sequenciais, para que eu organize tratamentos de longa duração (como ortodontia, próteses e implantes) com cronograma claro.

- O plano de tratamento deve ter título descritivo, data de criação, paciente associado e status geral (Em Elaboração, Ativo, Concluído).
- O dentista deve conseguir adicionar múltiplas etapas, indicando o nome do procedimento e a ordem de execução.
- Cada etapa criada deve iniciar automaticamente com o status "Pendente".
- Deve permitir reordenar ou remover etapas enquanto o plano estiver em elaboração.

Entregue: sim. Enquanto o plano está em elaboração, a tela permite reordenar as etapas com os botões ↑ e ↓ e removê-las. A data de criação aparece no cartão do plano.

### US04: Agendamento de consultas vinculado a etapas do tratamento

O registro original desta história foi excluído, então reconstruímos a história e os critérios abaixo a partir do código e das nossas tasks.

Como recepcionista, eu quero agendar e gerenciar consultas e, quando necessário, vinculá-las a uma etapa do tratamento, para que eu organize a agenda sem conflitos de horário e relacione os atendimentos ao plano do paciente.

- Cada consulta deve ter paciente, data e horários de início e término. O início deve estar no futuro, e o término deve ser posterior ao início.
- O sistema deve impedir a sobreposição de consultas não canceladas, mas permitir que uma comece no horário exato em que outra termina.
- O vínculo com uma etapa do tratamento deve ser opcional. Se informada, a etapa deve existir e pertencer ao mesmo paciente.
- Deve permitir confirmar, marcar como realizada, remarcar e cancelar consultas. Uma consulta cancelada libera o horário e não pode ser remarcada.
- A agenda deve mostrar as consultas por semana, e o prontuário deve mostrar as próximas consultas e o histórico do paciente.

Entregue: sim. As alterações da agenda passam por uma trava no banco de dados, por isso duas requisições simultâneas não conseguem ocupar o mesmo horário. Um teste automatizado envia 8 agendamentos simultâneos com horários sobrepostos e verifica que só um é gravado. A etapa vinculada é uma chave estrangeira no banco.

### US05: Acompanhamento do progresso e evolução clínica do tratamento

Como dentista, eu quero marcar etapas como concluídas e anexar notas de evolução clínica ao final de cada atendimento, para que eu acompanhe a evolução percentual do caso e mantenha o diário clínico atualizado.

- Ao concluir uma etapa, o profissional deve poder registrar observações em texto livre sobre o atendimento realizado.
- O sistema deve calcular e exibir automaticamente a barra de progresso percentual do plano (etapas concluídas / total de etapas).
- O plano deve ser sugerido para conclusão automática quando todas as etapas forem finalizadas.
- O prontuário deve exibir uma linha do tempo com o histórico cronológico de todas as evoluções.

Entregue: sim. O sistema sugere a conclusão, e o usuário a confirma.

### US06: Controle de pagamentos e parcelas do tratamento

Como dentista ou gestor do consultório, eu quero associar custos totais aos planos de tratamento e gerenciar o pagamento de parcelas, para que o consultório mantenha a gestão de receitas e reduza a inadimplência de tratamentos parcelados.

- Deve permitir definir valor total do plano, aplicação de descontos e número de parcelas.
- Cada parcela deve conter valor, data de vencimento, status (Pendente ou Pago) e data da baixa.
- Deve permitir registrar a forma de pagamento utilizada (dinheiro, cartão, Pix ou boleto).
- O sistema deve destacar visualmente as parcelas em atraso na ficha financeira do paciente.

Entregue: sim. O financeiro fica em cada plano de tratamento, no prontuário do paciente.

### US07: Emissão de receitas médicas, atestados e orientações pós-operatórias

Como dentista, eu quero gerar e exportar documentos médicos padronizados (receitas e atestados) vinculados à consulta do paciente, para que eu emita prescrições e comprovantes com rapidez e sem preenchimento manual de papéis.

- O sistema deve preencher automaticamente os dados do paciente (nome, CPF) e do dentista (nome, CRO) no documento.
- Deve permitir selecionar modelos de texto pré-configurados (atestado de comparecimento, receita simples, receita de controle especial).
- O documento gerado deve ser exportável para PDF pronto para impressão.

Entregue: sim. O vínculo com uma consulta é opcional, e os dados do dentista vêm da configuração do sistema.

### US08: Alertas de retorno e manutenções periódicas de pacientes

Como recepcionista, eu quero visualizar uma lista de pacientes com manutenções pendentes ou sem consultas há mais de 6 meses, para que a equipe possa entrar em contato preventivamente para agendar consultas de revisão.

- O sistema deve fornecer um filtro de pacientes com base no tempo decorrido desde a última consulta realizada.
- O painel deve destacar tratamentos ortodônticos sem registro de manutenção nos últimos 30 dias.
- Deve permitir marcar o status do contato com o paciente (Contatado, Não atendeu, Agendado).

Entregue: sim.

## Requisitos não funcionais

- **Integridade:** os dados devem ser validados, e o CPF deve ser único. Situação: atendido por validações na API e por uma restrição no banco.
- **Precisão financeira:** os cálculos monetários não devem perder centavos. Situação: atendido com BigDecimal e distribuição da sobra na primeira parcela.
- **Usabilidade:** a interface deve apresentar mensagens de erro compreensíveis e se adaptar a telas menores. Situação: há mensagens de erro e regras de CSS para telas menores.
- **Desempenho:** as consultas frequentes devem usar índices no banco. Situação: há índices para agendamentos, documentos e contatos, mas não foram encontradas medições de desempenho.
- **Manutenibilidade:** o código deve ser organizado por domínio e separar responsabilidades. Situação: atendido. Os pacotes não têm dependências circulares, e o teste DependenciasEntrePacotesTest impede que elas voltem a aparecer.
- **Testabilidade:** os testes de integração do backend não devem depender do PostgreSQL local. Situação: os testes foram configurados com H2 em memória.
- **Segurança:** o acesso aos dados deve exigir autenticação e respeitar perfis. Situação: não atendido. A versão atual não tem login nem perfis.

---

← [[Introdução|Home]] · [[Gestão do Projeto|Gestão-do-Projeto]] →
