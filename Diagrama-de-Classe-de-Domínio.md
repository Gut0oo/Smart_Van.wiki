![Diagrama de Classe de Domínio](https://raw.githubusercontent.com/wiki/Gut0oo/Smart_Van/imagens/dominio.png)

## 🔴​Código do diagrama de classe de domínio:
```
@startuml dominio
title
Modelo de domínio - Sistema de Transporte Escolar (Smart Van)
<size:6> </size>
<size:6> </size>
end title
hide empty members
skinparam shadowing false
skinparam defaultFontSize 12
skinparam class {
  BackgroundColor #F4F4F4
  BorderColor #666666
}

  class Usuario {
    - id : Long
    - nome : String
    - email : String
    - senha : String
    - cpf : String
    - telefone : String
    - tipo : TipoUsuario
    - status : StatusConta
    - dataCriacao : Instant
    - ultimoAcesso : Instant
  }
  class Responsavel
  class Motorista {
    - statusValidacao : StatusMotorista
  }
  class Administrador

  class Aluno {
    - id : Long
    - nome : String
    - dataNascimento : LocalDate
    - serie : String
  }
  class ResponsavelAluno {
    - parentesco : Parentesco
    - statusVinculo : StatusVinculo
    - acompanhaRota : boolean
  }
  class AlunoEndereco {
    - tipo : TipoEndereco
    - principal : boolean
  }
  class Endereco {
    - id : Long
    - logradouro : String
    - numero : String
    - complemento : String
    - bairro : String
    - cidade : String
    - uf : String
    - cep : String
    - latitude : BigDecimal
    - longitude : BigDecimal
  }
  class Escola {
    - id : Long
    - nome : String
    - telefone : String
  }
  class Veiculo {
    - id : Long
    - placa : String
    - modelo : String
    - ano : int
    - capacidade : int
    - tipo : TipoVeiculo
  }
  class Atendimento {
    - id : Long
    - horarioInicioAula : LocalTime
    - horarioSaidaMotorista : LocalTime
    - horarioSaidaEscola : LocalTime
    - valorMensal : BigDecimal
    + tetoChegada(margemMinutos) : LocalTime
  }

  class Contrato {
    - id : Long
    - valorMensal : BigDecimal
    - dataInicio : LocalDate
    - status : StatusContrato
    - dataSolicitacaoCancelamento : LocalDate
    - dataEncerramentoEfetivo : LocalDate
    - solicitanteCancelamento : TipoUsuario
    - motivoCancelamento : String
  }
  class Mensalidade {
    - id : Long
    - competencia : LocalDate
    - valor : BigDecimal
    - vencimento : LocalDate
    - status : StatusMensalidade
    - dataPagamento : LocalDate
  }

  class Rota {
    - id : Long
    - dataRota : LocalDate
    - tipo : TipoRota
    - status : StatusRota
    - horarioInicio : LocalTime
    - horarioFim : LocalTime
    - tempoEstimadoMinutos : Integer
    - distanciaKm : BigDecimal
    - minutosAcimaTeto : Integer
    - otimizada : boolean
    - polyline : String
  }
  class ParadaRota {
    - id : Long
    - ordem : int
    - tipoParada : TipoParada
    - horarioPrevisto : LocalTime
    - horarioRealizado : LocalTime
  }
  class Falta {
    - id : Long
    - dataFalta : LocalDate
    - motivo : String
    - dataRegistro : Instant
  }

  class Validacao {
    - id : Long
    - dataValidacao : Instant
    - decisao : StatusMotorista
    - parecer : String
  }
  class Documento {
    - id : Long
    - tipo : TipoDocumento
    - chaveArquivo : String
    - dataEnvio : Instant
    - validade : LocalDate
    - status : StatusDocumento
    - motivoRecusa : String
  }
  class Notificacao {
    - id : Long
    - tipo : TipoNotificacao
    - titulo : String
    - mensagem : String
    - referenciaId : Long
    - lida : boolean
    - dataCriacao : Instant
  }
  class Auditoria {
    - id : Long
    - usuarioId : Long
    - acao : String
    - entidade : String
    - entidadeId : Long
    - detalhes : String
    - dataRegistro : Instant
  }

Usuario <|-- Responsavel
Usuario <|-- Motorista
Usuario <|-- Administrador

Responsavel "1" -- "0..*" ResponsavelAluno : responde por
Aluno "1" -- "1..*" ResponsavelAluno
Aluno "1" -- "1..*" AlunoEndereco : mora em
Endereco "1" -- "0..*" AlunoEndereco
Aluno "0..*" --> "0..1" Escola : estuda em
Escola "0..*" --> "1" Endereco : fica em
Responsavel "0..*" --> "0..1" Endereco : reside em
Motorista "0..*" --> "0..1" Endereco : parte de

Motorista "1" -- "0..*" Veiculo : conduz
Motorista "1" -- "0..*" Atendimento : oferece
Atendimento "0..*" --> "1" Escola : atende

Responsavel "1" -- "0..*" Contrato : contratante
Motorista "1" -- "0..*" Contrato : contratado
Aluno "1" -- "0..*" Contrato : beneficiário
Contrato "0..*" --> "0..1" Atendimento : no horário
Contrato "1" *-- "0..*" Mensalidade : gera

Motorista "1" -- "0..*" Rota : executa
Rota "0..*" --> "1" Veiculo : usa
Rota "0..*" --> "1" Escola : vai para
Rota "0..*" --> "0..1" Atendimento : do horário
Rota "1" *-- "1..*" ParadaRota : contém
ParadaRota "0..*" --> "0..1" Aluno : atende
ParadaRota "0..*" --> "1" Endereco : em
Aluno "1" -- "0..*" Falta : registra

Administrador "1" -- "0..*" Validacao : registra
Motorista "1" -- "0..*" Validacao : avaliado em
Motorista "1" -- "0..*" Documento : envia
Documento "0..*" --> "0..1" Veiculo : sobre
Usuario "1" -- "0..*" Notificacao : recebe

package "Enumerações" {
  enum TipoUsuario {
    RESPONSAVEL
    MOTORISTA
    ADMINISTRADOR
  }
  enum StatusConta {
    PENDENTE
    ATIVA
    BLOQUEADA
  }
  enum StatusMotorista {
    PENDENTE
    EM_ANALISE
    VALIDADO
    REJEITADO
  }
  enum StatusContrato {
    PENDENTE
    ATIVO
    RECUSADO
    ENCERRADO
  }
  enum StatusMensalidade {
    PENDENTE
    PAGA
    ATRASADA
  }
  enum TipoRota {
    IDA
    VOLTA
  }
  enum StatusRota {
    PLANEJADA
    EM_ANDAMENTO
    CONCLUIDA
    CANCELADA
  }
  enum TipoParada {
    EMBARQUE
    DESEMBARQUE
  }
  enum TipoVeiculo {
    VAN
    MICRO_ONIBUS
    CARRO
  }
  enum Parentesco {
    PAI
    MAE
    AVO
    TIO
    RESPONSAVEL_LEGAL
    OUTRO
  }
  enum StatusVinculo {
    ATIVO
    INATIVO
  }
  enum TipoEndereco {
    RESIDENCIAL
    ALTERNATIVO
  }
  enum TipoDocumento {
    CNH
    COMPROVANTE_RESIDENCIA
    FICHA_CRIMINAL
    VISTORIA_VEICULO
  }
  enum StatusDocumento {
    EM_ANALISE
    APROVADO
    REJEITADO
    VENCIDO
  }
  enum TipoNotificacao {
    PROPOSTA_RECEBIDA
    PROPOSTA_ACEITA
    PROPOSTA_RECUSADA
    ROTA_GERADA
    MENSALIDADE_GERADA
    MENSALIDADE_ATRASADA
    MENSALIDADE_PAGA
    CANCELAMENTO_SOLICITADO
    CONTRATO_ENCERRADO
    CANCELAMENTO_COM_PENDENCIA
  }
}

legend right
  <b>Notas</b>
  Atendimento é um horário do motorista numa escola, com o preço
  (valorMensal); contratos e rotas são ligados a ele.
  Um aluno pode ter vários responsáveis (ResponsavelAluno) e
  vários endereços (AlunoEndereco), com um endereço principal.
  Contrato com cancelamento solicitado segue ATIVO até a
  dataEncerramentoEfetivo (próximo vencimento da mensalidade).
  Documento faz parte do domínio, mas o envio de documentos
  não foi implementado nesta versão.
endlegend
@enduml
```

## 🔴​Observações:
- `Usuario` é a classe base de `Responsavel`, `Motorista` e `Administrador`.
- `Atendimento` é um horário do motorista numa escola, com o preço cobrado (`valorMensal`). A busca, os contratos e as rotas trabalham por atendimento.
- `ResponsavelAluno` liga o aluno aos seus responsáveis (com o parentesco), e `AlunoEndereco` liga o aluno aos seus endereços, com um principal.
- `Contrato` gera as `Mensalidade`s e, quando o cancelamento é pedido, continua ATIVO até a `dataEncerramentoEfetivo`.
- `Rota` tem as `ParadaRota`s na ordem do percurso; a `Falta` tira o aluno da rota daquele dia.
- `Documento` faz parte do domínio, mas o envio de documentos não foi implementado nesta versão.
