# ➡️Diagramas de Sequências:
---

## 🔴​Criar Conta:
<img width="1158" height="961" alt="image" src="https://github.com/user-attachments/assets/b486f33d-6354-4497-b629-6f3fc1068474" />


### ⚫Codigo do diagrama:

```
@startuml seq01-criar-conta
title Criar conta de acesso no sistema
skinparam shadowing false
skinparam sequenceMessageAlign center

actor "Visitante" as V
participant "Front-end" as F
participant "API" as A
database "PostgreSQL" as DB
participant "Serviço de E-mail" as MAIL

V -> F: preenche e-mail, senha e tipo de perfil
F -> F: valida formato e força da senha
alt dados inválidos no cliente
  F --> V: exibe erros no formulário
else dados válidos
  F -> A: POST /auth/registrar
  activate A
  A -> DB: SELECT usuario WHERE email = ?
  DB --> A: resultado da consulta

  alt e-mail já cadastrado
    A --> F: 409 Conflict
    F --> V: informa que o e-mail já está em uso
  else e-mail disponível
    A -> A: gera hash da senha (bcrypt)
    A -> DB: INSERT usuario (email, hash, tipo, status = pendente)
    DB --> A: id do usuário
    A -> A: gera token de confirmação
    A -> MAIL: envia e-mail de confirmação
    A --> F: 201 Created
    deactivate A
    F --> V: instrui a confirmar o e-mail
  end
end

V -> F: acessa link de confirmação
F -> A: GET /auth/confirmar?token=...
activate A
A -> DB: UPDATE usuario SET status = ativo
DB --> A: confirmação
A --> F: 200 OK
deactivate A
F --> V: redireciona para a tela de login
@enduml
```

## 🔴​Autenticar:
<img width="1002" height="791" alt="image" src="https://github.com/user-attachments/assets/74f0d918-f1a1-4eac-a00e-5738a5e090de" />


### ⚫Codigo do diagrama:
```
@startuml seq02-autenticar
title Autenticar-se no sistema
skinparam shadowing false

actor "Usuário" as U
participant "Front-end" as F
participant "API" as A
database "PostgreSQL" as DB

U -> F: informa e-mail e senha
F -> A: POST /auth/login
activate A
A -> DB: SELECT usuario WHERE email = ?
DB --> A: registro do usuário

alt usuário não encontrado ou senha incorreta
  A -> A: compara hash da senha
  A --> F: 401 Unauthorized
  F --> U: exibe mensagem genérica de credencial inválida
else conta ainda não confirmada
  A --> F: 403 Forbidden
  F --> U: solicita confirmação do e-mail
else credenciais válidas
  A -> A: gera token JWT com id, tipo e expiração
  A -> DB: UPDATE usuario SET ultimo_acesso = now()
  A --> F: 200 OK + token + tipo de perfil
  deactivate A
  F -> F: armazena o token
  F --> U: redireciona ao painel correspondente ao perfil
end

note right of A
  A mensagem de erro não distingue
  e-mail inexistente de senha errada,
  para não permitir enumeração de contas.
end note
@enduml
```

## 🔴​Cadastro motorista:
<img width="958" height="948" alt="image" src="https://github.com/user-attachments/assets/9755f396-d7f1-42c7-b671-b4676d3a42c4" />


### ⚫Codigo do diagrama:

```
@startuml seq03-cadastro-motorista
title Manter dados cadastrais do motorista e do veículo
skinparam shadowing false

actor "Motorista" as M
participant "Front-end" as F
participant "API" as A
database "PostgreSQL" as DB

M -> F: preenche dados pessoais e do veículo
F -> A: POST /motoristas
activate A
A -> A: valida token JWT
alt token ausente ou expirado
  A --> F: 401 Unauthorized
  F --> M: redireciona para o login
else token válido
  A -> A: valida CPF, placa e capacidade
  alt dados inválidos
    A --> F: 422 Unprocessable Entity
    F --> M: destaca os campos com erro
  else dados válidos
    A -> DB: INSERT motorista (status = pendente)
    DB --> A: id do motorista
    A -> DB: INSERT veiculo vinculado ao motorista
    DB --> A: id do veículo
    A --> F: 201 Created
    deactivate A
    F --> M: confirma e direciona ao envio de documentos
  end
end

M -> F: seleciona as escolas atendidas
F -> A: PUT /motoristas/{id}/escolas
activate A
A -> DB: DELETE vínculos antigos
A -> DB: INSERT novos vínculos motorista-escola
DB --> A: confirmação
A --> F: 200 OK
deactivate A
F --> M: exibe as escolas atendidas
@enduml
```

## 🔴​Enviar documentos:
<img width="1459" height="893" alt="image" src="https://github.com/user-attachments/assets/e40f3325-a582-434c-a018-d55fcbd0d327" />


### ⚫Codigo do diagrama:
```
@startuml seq04-enviar-documentos
title Enviar documentos do motorista para análise
skinparam shadowing false

actor "Motorista" as M
participant "Front-end" as F
participant "API" as A
database "PostgreSQL" as DB
participant "Armazenamento\nde Objetos" as S3

M -> F: seleciona arquivo e tipo de documento
F -> F: valida extensão e tamanho
alt arquivo inválido
  F --> M: recusa o arquivo e explica o motivo
else arquivo válido
  F -> A: POST /documentos (multipart)
  activate A
  A -> A: valida token e perfil de motorista
  A -> A: verifica tipo MIME real do arquivo
  A -> S3: armazena arquivo em bucket privado
  S3 --> A: chave do objeto
  A -> DB: INSERT documento (tipo, chave, validade, status = em_analise)
  DB --> A: id do documento
  A --> F: 201 Created
  deactivate A
  F --> M: exibe o documento com status em análise
end

M -> F: consulta situação dos documentos
F -> A: GET /motoristas/{id}/documentos
activate A
A -> DB: SELECT documentos do motorista
DB --> A: lista de documentos
A --> F: 200 OK + lista com status individual
deactivate A
F --> M: exibe quais documentos ainda faltam

note right of S3
  O bucket é privado. A visualização
  ocorre por URL assinada temporária,
  gerada apenas para o administrador.
end note
@enduml
```

## 🔴​Validar motorista:
<img width="1393" height="1307" alt="image" src="https://github.com/user-attachments/assets/e4ae2283-af6a-4241-ae72-f2b73c43ee40" />


### ⚫Codigo do diagrama:
```
@startuml seq05-validar-motorista
title Analisar documentação e validar cadastro do motorista
skinparam shadowing false

actor "Administrador" as ADM
participant "Front-end" as F
participant "API" as A
database "PostgreSQL" as DB
participant "Armazenamento\nde Objetos" as S3
participant "Serviço de\nNotificações" as N

ADM -> F: abre a fila de validação
F -> A: GET /admin/validacoes?status=em_analise
activate A
A -> A: valida token e perfil de administrador
alt perfil sem permissão
  A --> F: 403 Forbidden
  F --> ADM: nega o acesso
else perfil autorizado
  A -> DB: SELECT motoristas com documentos em análise
  DB --> A: lista ordenada por data de envio
  A --> F: 200 OK + fila
  deactivate A
  F --> ADM: exibe a fila
end

ADM -> F: seleciona um motorista
F -> A: GET /admin/motoristas/{id}
activate A
A -> DB: SELECT motorista, veículo e documentos
DB --> A: dados completos
loop para cada documento
  A -> S3: gera URL assinada temporária
  S3 --> A: URL válida por tempo limitado
end
A --> F: 200 OK + dados e URLs
deactivate A
F --> ADM: exibe documentos, CNH, veículo e ficha criminal

ADM -> F: registra parecer e decide
F -> A: PATCH /admin/motoristas/{id}/validacao
activate A
alt documentação aprovada
  A -> DB: UPDATE motorista SET status = validado
  A -> DB: UPDATE documentos SET status = aprovado
  A -> DB: INSERT log de auditoria (admin, data, decisão)
  A -> N: notifica motorista sobre a aprovação
  A --> F: 200 OK
  F --> ADM: confirma a validação
else documentação rejeitada
  A -> DB: UPDATE motorista SET status = rejeitado
  A -> DB: UPDATE documentos SET status = rejeitado, motivo
  A -> DB: INSERT log de auditoria
  A -> N: notifica motorista com o motivo da recusa
  A --> F: 200 OK
  deactivate A
  F --> ADM: confirma a rejeição
end

note over DB
  Somente motoristas com status validado
  são retornados na busca do responsável.
end note
@enduml
```
## 🔴​Cadastro responsavel aluno:
<img width="1112" height="1097" alt="image" src="https://github.com/user-attachments/assets/6d42df77-6226-4823-b1f4-0092f9da0109" />


### ⚫Codigo do diagrama:
```
@startuml seq06-cadastro-responsavel-aluno
title Manter cadastro de responsável e de aluno
skinparam shadowing false

actor "Responsável" as R
participant "Front-end" as F
participant "API" as A
database "PostgreSQL" as DB

R -> F: preenche dados pessoais e endereço
F -> A: POST /responsaveis
activate A
A -> A: valida token e perfil
A -> A: valida CPF e CEP
alt dados inválidos
  A --> F: 422 Unprocessable Entity
  F --> R: destaca os campos com erro
else dados válidos
  A -> DB: INSERT endereco
  DB --> A: id do endereço
  A -> DB: INSERT responsavel vinculado ao usuário
  DB --> A: id do responsável
  A --> F: 201 Created
  deactivate A
  F --> R: confirma e direciona ao cadastro de aluno
end

R -> F: solicita cadastro de aluno
F -> A: GET /escolas
activate A
A -> DB: SELECT escolas
DB --> A: lista de escolas
A --> F: 200 OK + escolas
deactivate A
F --> R: exibe formulário com seleção de escola

R -> F: informa nome, nascimento, série, escola e ponto de embarque
F -> A: POST /alunos
activate A
A -> A: verifica se a escola existe
A -> DB: INSERT aluno vinculado ao responsável e à escola
DB --> A: id do aluno
A --> F: 201 Created
deactivate A
F --> R: exibe o aluno na lista do painel

note right of A
  Coleta mínima de dados do menor,
  conforme LGPD: apenas o necessário
  para identificar e transportar.
end note
@enduml
```
## 🔴​Buscar motorista:
<img width="1321" height="986" alt="image" src="https://github.com/user-attachments/assets/47e74b0d-bef0-4e1a-a3e0-3444a4d0d4dd" />

### ⚫Codigo do diagrama:
```
@startuml seq07-buscar-motorista
title Buscar motoristas validados por escola ou cidade
skinparam shadowing false

actor "Responsável" as R
participant "Front-end" as F
participant "API" as A
database "PostgreSQL" as DB

R -> F: aplica filtros de escola, cidade ou nome
F -> A: GET /motoristas?escola=&cidade=&nome=
activate A
A -> A: valida token e perfil de responsável

alt responsável sem aluno cadastrado
  A --> F: 409 Conflict
  F --> R: solicita cadastrar um aluno antes de buscar
else responsável apto
  A -> DB: SELECT motoristas WHERE status = validado E filtros
  DB --> A: motoristas encontrados
  loop para cada motorista
    A -> DB: SELECT contratos ativos do motorista
    DB --> A: quantidade de contratos
    A -> A: calcula vagas restantes pela capacidade do veículo
  end
  A --> F: 200 OK + lista com vagas disponíveis
  deactivate A
  alt nenhum resultado
    F --> R: informa ausência de motoristas para o filtro
  else há resultados
    F --> R: exibe a lista de motoristas
  end
end

R -> F: abre o perfil de um motorista
F -> A: GET /motoristas/{id}/publico
activate A
A -> DB: SELECT dados públicos, veículo e escolas atendidas
DB --> A: dados
A --> F: 200 OK
deactivate A
F --> R: exibe perfil com selo de validação

note right of DB
  A cláusula status = validado é
  condição obrigatória da consulta.
  É a barreira central do sistema.
end note
@enduml
```
## 🔴​Contratação:
<img width="1312" height="1476" alt="image" src="https://github.com/user-attachments/assets/9e0b38a0-7973-4745-94a7-2b83282d5929" />


### ⚫Codigo do diagrama:
```
@startuml seq08-contratacao
title Enviar proposta de contratação e aceite pelo motorista
skinparam shadowing false

actor "Responsável" as R
participant "Front-end" as F
participant "API" as A
database "PostgreSQL" as DB
participant "Serviço de\nNotificações" as N
actor "Motorista" as M

R -> F: seleciona aluno, valor e mensagem
F -> A: POST /contratos
activate A
A -> A: valida token e propriedade do aluno

alt aluno não pertence ao responsável
  A --> F: 403 Forbidden
  F --> R: nega a operação
else motorista sem vaga disponível
  A -> DB: SELECT contratos ativos do motorista
  DB --> A: contagem
  A --> F: 409 Conflict
  F --> R: informa que o motorista está sem vagas
else já existe proposta pendente para o aluno
  A --> F: 409 Conflict
  F --> R: informa a duplicidade
else proposta permitida
  A -> DB: INSERT contrato (status = pendente, valor, aluno)
  DB --> A: id do contrato
  A -> N: notifica o motorista sobre a nova proposta
  A --> F: 201 Created
  deactivate A
  F --> R: confirma o envio da proposta
end

N -> M: entrega a notificação
M -> F: abre a lista de propostas recebidas
F -> A: GET /contratos?status=pendente
activate A
A -> DB: SELECT propostas do motorista
DB --> A: lista com responsável, aluno e valor
A --> F: 200 OK
deactivate A
F --> M: exibe as propostas

M -> F: decide sobre a proposta
F -> A: PATCH /contratos/{id}
activate A
alt motorista aceita
  A -> DB: SELECT capacidade e contratos ativos
  DB --> A: verificação de vaga
  alt vaga indisponível no momento do aceite
    A --> F: 409 Conflict
    F --> M: informa que a vaga foi ocupada
  else vaga disponível
    A -> DB: UPDATE contrato SET status = ativo, data_inicio = hoje
    A -> N: notifica o responsável sobre o aceite
    A --> F: 200 OK
    F --> M: confirma o contrato ativo
  end
else motorista recusa
  A -> DB: UPDATE contrato SET status = recusado
  A -> N: notifica o responsável sobre a recusa
  A --> F: 200 OK
  deactivate A
  F --> M: confirma a recusa
end
@enduml
```

## 🔴​Registrar falta:
<img width="1105" height="920" alt="image" src="https://github.com/user-attachments/assets/d5dfbe24-7ed1-4842-88e7-bae8dfe615aa" />

### ⚫​Codigo do diagrama:

```
@startuml seq09-registrar-falta
title Registrar falta de aluno em data futura
skinparam shadowing false

actor "Responsável" as R
participant "Front-end" as F
participant "API" as A
database "PostgreSQL" as DB
participant "Serviço de\nNotificações" as N

R -> F: abre o calendário e seleciona a data
F -> A: POST /faltas
activate A
A -> A: valida token e propriedade do aluno

alt data no passado ou no dia corrente após o horário limite
  A --> F: 422 Unprocessable Entity
  F --> R: informa que a falta deve ser registrada com antecedência
else aluno sem contrato ativo
  A --> F: 409 Conflict
  F --> R: informa a ausência de contrato
else falta já registrada para a data
  A --> F: 409 Conflict
  F --> R: informa a duplicidade
else registro permitido
  A -> DB: INSERT falta (aluno, data, motivo)
  DB --> A: id da falta
  A -> N: notifica o motorista sobre a ausência
  A --> F: 201 Created
  deactivate A
  F --> R: marca a data no calendário
end

opt cancelamento do registro
  R -> F: remove a marcação
  F -> A: DELETE /faltas/{id}
  activate A
  A -> DB: DELETE falta
  A -> N: notifica o motorista sobre o cancelamento
  A --> F: 204 No Content
  deactivate A
  F --> R: desmarca a data
end
@enduml
```

## 🔴​Geral nota:
<img width="1424" height="1094" alt="image" src="https://github.com/user-attachments/assets/a9f26bde-2dc5-455d-a1b8-ac43431c0a0e" />

### ⚫Codigo do diagrama:

```
@startuml seq10-gerar-rota
title Gerar rota do dia para os alunos atendidos
skinparam shadowing false

actor "Motorista" as M
participant "Front-end" as F
participant "API" as A
database "PostgreSQL" as DB
participant "Serviço de Mapas" as MAPAS
participant "Serviço de\nNotificações" as N

M -> F: abre a rota do dia
F -> A: GET /rotas/hoje
activate A
A -> A: valida token e perfil de motorista
A -> DB: SELECT contratos ativos do motorista
DB --> A: alunos, endereços e escolas

alt nenhum contrato ativo
  A --> F: 200 OK + rota vazia
  F --> M: informa ausência de alunos para hoje
else há contratos ativos
  A -> DB: SELECT faltas registradas para a data
  DB --> A: alunos ausentes
  A -> A: remove as paradas dispensadas

  alt rota já calculada hoje e sem alterações
    A -> DB: SELECT rota da data
    DB --> A: rota persistida
    A --> F: 200 OK + rota em cache
  else recálculo necessário
    A -> MAPAS: solicita ordenação e tempo estimado das paradas
    activate MAPAS
    alt serviço indisponível ou limite excedido
      MAPAS --> A: erro
      deactivate MAPAS
      A -> A: aplica ordenação padrão por proximidade de CEP
      A --> F: 200 OK + rota não otimizada + aviso
      F --> M: exibe a rota com aviso de indisponibilidade
    else resposta obtida
      MAPAS --> A: ordem otimizada e tempo estimado
      A -> DB: INSERT rota (data, ordem, tempo estimado)
      DB --> A: id da rota
      A -> N: envia tempo estimado aos responsáveis
      A --> F: 200 OK + rota otimizada
      deactivate A
      F --> M: exibe paradas na ordem e alunos ausentes destacados
    end
  end
end
@enduml
```

## 🔴​Mesalidades:
<img width="1868" height="1276" alt="image" src="https://github.com/user-attachments/assets/b683b447-4753-414f-aa01-f641370010c4" />

### ⚫Codigo do diagrama:
```
@startuml seq11-mensalidades
title Gerar mensalidades e registrar pagamento
skinparam shadowing false

participant "Agendador" as S
participant "Rotina de\nCobrança" as J
database "PostgreSQL" as DB
participant "Serviço de\nNotificações" as N
actor "Motorista" as M
actor "Responsável" as R
participant "Front-end" as F
participant "API" as A

== Geração automática, sem interação de usuário ==

S -> J: dispara no primeiro dia do mês
activate J
J -> DB: SELECT contratos WHERE status = ativo
DB --> J: contratos vigentes

loop para cada contrato ativo
  J -> DB: SELECT mensalidade da competência
  DB --> J: resultado
  alt mensalidade já existe
    J -> J: ignora, evitando duplicidade
  else não existe
    J -> DB: INSERT mensalidade (competência, valor, vencimento, pendente)
    DB --> J: id da mensalidade
    J -> N: envia aviso de vencimento ao responsável
  end
end
J --> S: encerra a execução e registra o log
deactivate J

== Consulta e baixa manual ==

R -> F: consulta mensalidades
F -> A: GET /mensalidades
activate A
A -> DB: SELECT mensalidades dos contratos do responsável
DB --> A: lista com status
A --> F: 200 OK
deactivate A
F --> R: exibe competências, valores e situação

M -> F: registra o recebimento de uma mensalidade
F -> A: PATCH /mensalidades/{id}
activate A
A -> A: valida que o contrato pertence ao motorista
alt mensalidade já quitada
  A --> F: 409 Conflict
  F --> M: informa que já consta como paga
else baixa permitida
  A -> DB: UPDATE mensalidade SET status = paga, data_pagamento = hoje
  A -> DB: INSERT log de auditoria
  A -> N: notifica o responsável sobre a baixa
  A --> F: 200 OK
  deactivate A
  F --> M: confirma o registro
end

note over J
  Fluxo sem ator humano e sem requisição HTTP.
  O gatilho é temporal, diferente do restante
  da aplicação, que responde a requisições.
end note
@enduml
```
## 🔴​Cancelamento:
<img width="1854" height="1432" alt="image" src="https://github.com/user-attachments/assets/9c1447e9-9e18-4bc0-bbb1-2497aa50784c" />

### ⚫Codigo do diagrama:
```
@startuml seq12-cancelamento
title Solicitar cancelamento de contrato com aviso prévio
skinparam shadowing false

actor "Solicitante\n(responsável ou motorista)" as SOL
participant "Front-end" as F
participant "API" as A
database "PostgreSQL" as DB
participant "Serviço de\nNotificações" as N
participant "Agendador" as S
participant "Rotina de\nEncerramento" as J

SOL -> F: solicita cancelamento e informa o motivo
F --> SOL: exibe a data de encerramento efetivo e pede confirmação
SOL -> F: confirma
F -> A: POST /contratos/{id}/cancelamento
activate A
A -> A: valida token e participação no contrato

alt solicitante não é parte do contrato
  A --> F: 403 Forbidden
  F --> SOL: nega a operação
else contrato não está ativo
  A --> F: 409 Conflict
  F --> SOL: informa que o contrato não pode ser cancelado
else já existe solicitação registrada
  A --> F: 409 Conflict
  F --> SOL: informa a solicitação anterior e a data efetiva
else solicitação válida
  A -> A: calcula data efetiva = hoje + 30 dias
  A -> DB: UPDATE contrato SET data_solicitacao, data_encerramento, solicitante
  note right of DB
    O status permanece ativo.
    Nenhum registro é excluído.
  end note
  DB --> A: confirmação
  A -> DB: INSERT log de auditoria
  A -> N: notifica a outra parte com a data efetiva
  A --> F: 200 OK + data de encerramento
  deactivate A
  F --> SOL: confirma e exibe a data efetiva
end

== Durante os 30 dias seguintes ==

note over A, DB
  O contrato segue ativo: rotas continuam
  sendo geradas e mensalidades continuam
  sendo emitidas normalmente.
end note

== Encerramento automático na data efetiva ==

S -> J: dispara diariamente
activate J
J -> DB: SELECT contratos WHERE data_encerramento <= hoje E status = ativo
DB --> J: contratos vencidos

loop para cada contrato vencido
  J -> DB: UPDATE contrato SET status = encerrado
  J -> DB: SELECT mensalidades pendentes do contrato
  DB --> J: pendências
  opt há mensalidades em aberto
    J -> N: informa as pendências às partes
  end
  J -> N: comunica o encerramento a ambas as partes
  J -> DB: INSERT log de auditoria
end
J --> S: encerra a execução
deactivate J
@enduml
```