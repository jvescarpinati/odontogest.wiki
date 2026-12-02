## Projeto arquitetural

O navegador acessa a interface em React, que envia requisições HTTP com dados em JSON para a API em Spring Boot. A API aplica as regras de negócio e grava os dados no PostgreSQL com Spring Data JPA. Os PDFs são gerados pela API.

Durante o desenvolvimento, o Vite atende na porta 5173 e encaminha as chamadas que começam com /api para o backend, na porta 8080.

O sistema usa uma arquitetura cliente-servidor. O backend é uma única aplicação, organizada em pacotes por domínio e com separação entre controllers, services e repositories.

<p align="center">
  <img src="images/img-13.png" alt="Diagrama de arquitetura do sistema, do usuário ao banco de dados." width="624">
  <br>
  <em>Diagrama de arquitetura do sistema, do usuário ao banco de dados.</em>
</p>

### Tecnologias

| Camada | Tecnologias |
|---|---|
| Frontend | React 19 e Vite 6 |
| Backend | Java 17, Spring Boot 3.3.5, Spring Data JPA, Bean Validation e Maven |
| Banco de dados | PostgreSQL |
| Geração de PDF | OpenPDF 2.0.3 |
| Testes | Spring Boot Test e H2 no backend; Vitest, Testing Library e jsdom no frontend |

## Projeto de componentes

- **backend/**: API e testes em Java. O código é dividido por domínio em paciente, anamnese, agendamento, tratamento, evolucao, documento e retorno. O pacote common reúne exceções e o tratamento geral de erros. O financeiro fica no pacote tratamento.
- **frontend/**: interface em React. As telas e seus testes ficam em src/components, as chamadas à API em src/api.js e as funções auxiliares em src/utils. A navegação é controlada por estado em App.jsx, sem biblioteca de rotas.
- **database/**: scripts SQL de referência.

Em geral, os controllers recebem as requisições, os services coordenam as operações e os repositories acessam o banco. Parte das regras fica nas entidades, como em PlanoTratamento e ParcelaPagamento. A consulta da evolução clínica também passa por um service, o EvolucaoClinicaService.

O diagrama de pacotes mostra os imports diretos entre os pacotes do backend. O diagrama de classes mostra as entidades e suas associações. O agendamento tem uma associação JPA com a etapa do tratamento, gravada no banco como chave estrangeira. O diagrama de implantação representa o ambiente local de desenvolvimento.

<p align="center">
  <img src="images/img-14.png" alt="Diagrama de pacotes do backend, com as dependências entre os pacotes de domínio." width="487">
  <br>
  <em>Diagrama de pacotes do backend, com as dependências entre os pacotes de domínio.</em>
</p>

<p align="center">
  <img src="images/img-15.png" alt="Diagrama de classes com as principais entidades do sistema." width="624">
  <br>
  <em>Diagrama de classes com as principais entidades do sistema.</em>
</p>

<p align="center">
  <img src="images/img-16.png" alt="Diagrama de implantação no ambiente de desenvolvimento." width="167">
  <br>
  <em>Diagrama de implantação no ambiente de desenvolvimento.</em>
</p>

### Modelo de dados

| Tabela | Conteúdo | Relacionamentos |
|---|---|---|
| paciente | Dados cadastrais e situação do cadastro | Referenciada por anamnese, agendamento, plano, documento e contato |
| anamnese | Histórico de saúde | Uma por paciente |
| agendamento | Horários, status e observações das consultas | Paciente e, opcionalmente, uma etapa de tratamento (chave estrangeira) |
| plano_tratamento | Título, status, tipo ortodôntico, valor e desconto | Paciente |
| etapa_tratamento | Procedimento, ordem, status e data de conclusão | Plano de tratamento |
| evolucao_clinica | Observações e data do registro | Plano e etapa |
| parcela_pagamento | Valor, vencimento, status e dados da baixa | Plano de tratamento |
| documento_emitido | Modelo, texto, dentista responsável e data de emissão | Paciente e, opcionalmente, agendamento |
| contato_retorno | Resultado, observação e data do contato | Paciente |
| controle_agenda | Registro único usado como trava, para que as alterações da agenda aconteçam uma de cada vez | Nenhum |

## Propriedades de projeto

Os exemplos a seguir mostram como quatro propriedades de projeto aparecem no código do sistema.

### Ocultamento de informação

O status da parcela é um atributo privado. O pagamento passa pelo método darBaixa, que valida a operação antes de alterar os dados. O trecho abaixo, da classe ParcelaPagamento, mostra a primeira validação:

```java
if (isPaga()) {
    throw new ConflitoException("Esta parcela já foi paga.");
}
```

### Coesão

A classe CpfUtils reúne apenas operações relacionadas ao CPF: normalização, validação e cálculo dos dígitos verificadores. Seus métodos públicos são:

```java
public static String normalizar(String cpf)
public static boolean isValido(String cpf)
```

### Acoplamento

Os services recebem suas dependências pelo construtor, o que facilita a substituição delas nos testes. Além disso, o pacote tratamento não depende dos pacotes agendamento e evolucao. Ele declara as interfaces ConsultasDaEtapa e RegistroDeEvolucao, que são implementadas por AgendamentoService e EvolucaoClinicaService. Essa inversão de dependência elimina os ciclos entre os pacotes. Os atributos abaixo, da classe PlanoTratamentoService, mostram as duas interfaces:

```java
private final ConsultasDaEtapa consultasDaEtapa;
private final RegistroDeEvolucao registroDeEvolucao;
```

### Integridade conceitual

Os pacotes de domínio seguem a mesma organização, com controllers, services e repositories. Os erros também têm um formato único: as regras lançam ConflitoException ou NaoEncontradoException, e o GlobalExceptionHandler monta todas as respostas de erro da API. Os trechos abaixo são da classe EtapaTratamento e do GlobalExceptionHandler, respectivamente:

```java
throw new ConflitoException("Esta etapa já foi concluída.");
new ErroResponse(status.value(), msg, campos, LocalDateTime.now())
```

---

← [[Gestão do Projeto|Gestão-do-Projeto]] · [[Conclusão|Conclusão]] →
