<p align="center">
  <img src="images/logo.webp" alt="Logo do OdontoGest" width="500">
</p>

# Introdução: OdontoGest

O OdontoGest é um sistema web de apoio à rotina de consultórios odontológicos. Ele reúne o cadastro de pacientes, a anamnese, a agenda, os planos de tratamento, o controle de pagamentos, a emissão de documentos em PDF e os alertas de retorno.

O projeto é o Trabalho Final da disciplina Processo de Desenvolvimento de Software, do Bacharelado em Sistemas de Informação da Universidade Federal de Uberlândia (UFU).

Repositório: [github.com/jvescarpinati/odontogest](https://github.com/jvescarpinati/odontogest)

Equipe: Grupo 20

- João Gabriel Neubern Osório Soares
- João Vitor Silva Escarpinati
- Melissa Oliveira Nobre
- Otávio Cortes Franco
- Pedro Henrique Santana de Aragão
- Yan Braga Melo

## Motivação

A rotina de um consultório odontológico envolve dados cadastrais, histórico de saúde, consultas, tratamentos e pagamentos. O OdontoGest reúne essas informações para facilitar o trabalho de dentistas e recepcionistas. Escolhemos o tema por acaso: uma pessoa do grupo estava indo ao dentista com frequência, e a ideia surgiu dessa experiência.

## Telas do sistema

<p align="center">
  <img src="images/img-01.png" alt="Tela de pacientes, com a busca por nome ou CPF e a lista de cadastros." width="500">
  <br>
  <em>Tela de pacientes, com a busca por nome ou CPF e a lista de cadastros.</em>
</p>

<p align="center">
  <img src="images/img-02.png" alt="Agenda semanal, com as ações disponíveis para cada consulta conforme o status." width="545">
  <br>
  <em>Agenda semanal, com as ações disponíveis para cada consulta conforme o status.</em>
</p>

<p align="center">
  <img src="images/img-03.png" alt="Controle de pagamentos do plano, com as parcelas e o destaque das que estão em atraso." width="571">
  <br>
  <em>Controle de pagamentos do plano, com as parcelas e o destaque das que estão em atraso.</em>
</p>

<p align="center">
  <img src="images/img-04.png" alt="Emissão de documento, com o atestado preenchido com os dados do paciente." width="533">
  <br>
  <em>Emissão de documento, com o atestado preenchido com os dados do paciente.</em>
</p>

<p align="center">
  <img src="images/img-05.png" alt="Painel de retornos e manutenções, com o alerta de ortodontia e os pacientes para contatar." width="563">
  <br>
  <em>Painel de retornos e manutenções, com o alerta de ortodontia e os pacientes para contatar.</em>
</p>

<p align="center">
  <img src="images/img-06.png" alt="Prontuário do paciente, com anamnese, consultas, documentos, planos de tratamento e evolução clínica." width="367">
  <br>
  <em>Prontuário do paciente, com anamnese, consultas, documentos, planos de tratamento e evolução clínica.</em>
</p>

## Funcionalidades

| História | Funcionalidade | O que o sistema faz |
|---|---|---|
| US01 | Pacientes | Cadastra, edita e busca pacientes por nome ou CPF, com validação do CPF. |
| US02 | Anamnese | Registra alergias, condições preexistentes, medicamentos em uso e alertas graves. As alergias e os alertas graves aparecem em destaque no topo do prontuário. |
| US03 | Planos de tratamento | Organiza o tratamento em etapas ordenadas. Cada etapa descreve um procedimento. Enquanto o plano está em elaboração, as etapas podem ser reordenadas e removidas. |
| US04 | Agenda | Agenda, confirma, remarca e cancela consultas, e registra as realizadas. Impede conflitos de horário, inclusive em agendamentos simultâneos. |
| US05 | Progresso e evolução clínica | Calcula o percentual concluído do plano e registra cada etapa concluída em uma linha do tempo. |
| US06 | Financeiro | Define valor, desconto e parcelas do plano, registra pagamentos e destaca parcelas em atraso. |
| US07 | Documentos | Emite atestados, receitas e orientações pós-operatórias em PDF a partir de modelos editáveis. |
| US08 | Retornos | Lista pacientes sem consulta recente e tratamentos ortodônticos sem manutenção, e registra os contatos da recepção. |

---

[[Requisitos|Requisitos]] →
