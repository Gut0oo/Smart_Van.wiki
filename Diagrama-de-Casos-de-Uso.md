![Diagrama de Casos de Uso](https://raw.githubusercontent.com/wiki/Gut0oo/Smart_Van/imagens/casos-de-uso.png)

## 🔴​Código do diagrama de caso de uso:
```
@startuml
left to right direction
title
Diagrama de Casos de Uso - Smart Van
<size:6> </size>
<size:6> </size>
<size:6> </size>
<size:6> </size>
end title
skinparam packageStyle rectangle
skinparam nodesep 12
skinparam ranksep 60
skinparam usecase {
  BackgroundColor #F4F4F4
  BorderColor #666666
}
skinparam actorStyle awesome
skinparam usecase<<não implementado>> {
  BackgroundColor #FFFFFF
  BorderColor #9E9E9E
  FontColor #9E9E9E
  StereotypeFontColor #9E9E9E
  BorderStyle dashed
}
skinparam shadowing false
skinparam defaultFontSize 12

actor "Usuário" as U
actor "Responsável" as R
actor "Motorista" as M
actor "Serviço de Mapas" as MAPAS
actor "Serviço de Notificações" as NOTIF
actor "Administrador" as A

U <|-- R
U <|-- M

rectangle "Sistema de Transporte Escolar" {

  usecase "Criar conta de acesso\nno sistema" as UC01
  usecase "Autenticar-se\nno sistema" as UC02
  usecase "Alterar credenciais\nde acesso" as UC03 <<não implementado>>

  usecase "Manter dados cadastrais\ndo responsável" as UC04
  usecase "Manter cadastro de aluno\nvinculado ao responsável" as UC05
  usecase "Buscar motoristas validados\npor escola ou cidade" as UC06
  usecase "Enviar proposta de\ncontratação ao motorista" as UC07
  usecase "Negociar valor e condições\nda proposta" as UC08
  usecase "Registrar falta de aluno\nem data futura" as UC09
  usecase "Consultar mensalidades e\nsituação de pagamento" as UC10
  usecase "Solicitar cancelamento de\ncontrato com aviso prévio" as UC11

  usecase "Manter dados cadastrais\ndo motorista e do veículo" as UC12
  usecase "Enviar documentos do\nmotorista para análise" as UC13 <<não implementado>>
  usecase "Aceitar ou recusar proposta\nde contratação recebida" as UC14
  usecase "Gerar rota do dia para\nos alunos atendidos" as UC15
  usecase "Calcular rota otimizada\ne tempo estimado" as UC16
  usecase "Notificar responsáveis sobre\ntempo estimado de chegada" as UC17
  usecase "Consultar calendário de faltas\ndos alunos atendidos" as UC18 <<não implementado>>
  usecase "Emitir cobrança mensal\ndo contrato" as UC19
  usecase "Registrar pagamento de\nmensalidade recebida" as UC20

  usecase "Analisar documentação e\nvalidar cadastro do motorista" as UC21
  usecase "Verificar CNH, ficha criminal\ne vistoria do veículo" as UC22 <<não implementado>>
}

U --> UC01
U --> UC02
U --> UC03

R --> UC04
R --> UC05
R --> UC06
R --> UC07
R --> UC09
R --> UC10
R --> UC11

M --> UC12
M --> UC13
M --> UC14
M --> UC15
M --> UC18
M --> UC19
M --> UC20
M --> UC11

UC21 <-- A

UC07 ..> UC08 : <<include>>
UC15 ..> UC16 : <<include>>
UC15 ..> UC17 : <<extend>>
UC21 ..> UC22 : <<include>>
UC21 ..> UC13 : <<include>>

UC16 --> MAPAS
UC17 --> NOTIF

NOTIF -[hidden]down- A

legend right
  <b>Regras</b>
  - Somente motoristas com cadastro validado aparecem nos resultados da busca (UC06).
  - O contrato cancelado segue ativo até o próximo vencimento da mensalidade
    e é encerrado nesse dia, sem gerar cobrança nova (UC11).

  Casos com borda tracejada e <<não implementado>> fazem parte do projeto,
  mas não foram implementados nesta versão.
endlegend

@enduml
```