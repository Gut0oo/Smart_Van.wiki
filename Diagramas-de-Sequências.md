# ➡️Diagramas de Sequências:
---

## 🔴​Buscar motorista:
<img width="1321" height="986" alt="image" src="https://github.com/user-attachments/assets/47e74b0d-bef0-4e1a-a3e0-3444a4d0d4dd" />
<img width="1321" height="986" alt="image" src="https://github.com/user-attachments/assets/bea5e10f-caf6-4e77-b908-772b36dc7a34" />

### ⚫Codigo do diagrama:
```
@startuml seq01-buscar-motorista
title Criar conta de acesso no sistema
skinparam shadowing false
skinparam sequenceMessageAlign center

actor "Visitante" as V
participant "Front-end" as F
participant "ServicoUsuario" as S
participant "usuarios : RepositorioUsuario" as Repo
participant "Serviço de E-mail" as MAIL

V -> F: preencherDados(email, senha, tipoUsuario)
F -> F: validarFormatoEForca(email, senha)
alt dados inválidos no cliente
  F --> V: exibirErrosFormulario()
else dados válidos
  F -> S: registrarUsuario(email, senha, tipoUsuario)
  activate S
  S -> Repo: existeUsuarioCom(email)
  Repo --> S: emailExiste (boolean)

  alt e-mail já cadastrado
    S --> F: lanca Excecao(EmailJaCadastrado)
    F --> V: exibirMensagem("E-mail já está em uso")
  else e-mail disponível
    S -> S: senhaHash = codificarSenha(senha)
    
    create participant "novoUsuario : Usuario" as U
    S -> U: <<create>> Usuario(email, senhaHash, tipoUsuario, StatusConta.PENDENTE)
    
    S -> Repo: adicionar(novoUsuario)
    Repo --> S: usuarioSalvo
    
    S -> S: token = gerarTokenConfirmacao(novoUsuario.id)
    S -> MAIL: enviarEmailConfirmacao(email, token)
    
    S --> F: RegistroRealizadoDTO
    deactivate S
    F --> V: instruirConfirmacaoEmail()
  end
end

V -> F: acessarLinkConfirmacao(token)
F -> S: confirmarConta(token)
activate S
S -> Repo: usuario = buscarPorToken(token)
activate Repo
Repo --> S: usuarioEncontrado
deactivate Repo

S -> U: setStatus(StatusConta.ATIVA)
S -> Repo: atualizar(usuarioEncontrado)

S --> F: ConfirmacaoSucessoDTO
deactivate S
F --> V: redirecionarParaLogin()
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

## 🔴​Geral Rota:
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