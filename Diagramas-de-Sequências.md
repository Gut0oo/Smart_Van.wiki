# ➡️Diagramas de Sequências:
---

## 🔴​Buscar motorista:
![Buscar motorista](https://raw.githubusercontent.com/wiki/Gut0oo/Smart_Van/imagens/seq-buscar-motorista.png)

### ⚫Codigo do diagrama:
```
@startuml seq07-buscar-motorista
title Buscar motoristas validados por escola, horário, cidade ou nome
skinparam shadowing false
skinparam sequenceMessageAlign center

actor "Responsável" as R
participant "Front-end" as F
participant "ServicoContratacao" as S
participant "alunos :\nRepositorioResponsavelAluno" as RepoAluno
participant "atendimentos :\nRepositorioAtendimento" as RepoAt
participant "veiculos :\nRepositorioVeiculo" as RepoVeic
participant "contratos :\nRepositorioContrato" as RepoContrato

R -> F: preencherFiltros(escola, horarioAula, cidade, nome)
F -> S: buscarMotoristas(idResponsavel, escola, horarioAula, cidade, nome)
activate S

S -> RepoAluno: possuiAlunoCadastrado(idResponsavel)
activate RepoAluno
RepoAluno --> S: possuiAluno : boolean
deactivate RepoAluno

alt possuiAluno == false
  S --> F: lanca Excecao(AlunoObrigatorio)
  F --> R: solicitarCadastroDeAluno()
else escola e nome vazios
  S --> F: lanca Excecao(Validacao)
  F --> R: exibirMensagem("Informe a escola ou o nome do motorista")
else filtros válidos
  S -> RepoAt: buscarPorFiltros(escola, horarioAula ± 30 min, cidade, nome, StatusMotorista.VALIDADO)
  activate RepoAt
  RepoAt --> S: atendimentos : List<Atendimento>
  deactivate RepoAt

  S -> RepoVeic: maiorCapacidadePorMotorista(motoristas)
  activate RepoVeic
  RepoVeic --> S: capacidades
  deactivate RepoVeic

  S -> RepoContrato: contarAtivosPorAtendimento(atendimentos)
  activate RepoContrato
  RepoContrato --> S: contratosAtivos
  deactivate RepoContrato

  S -> S: vagasRestantes = capacidade - contratosAtivos (por atendimento)
  S -> S: com escola, remover atendimentos sem vaga
  S --> F: listaResultados : List<MotoristaBuscaDTO>
  deactivate S

  alt listaResultados.isEmpty()
    F --> R: exibirMensagem("Nenhum motorista encontrado para o filtro")
  else possui resultados
    F --> R: exibirMotoristasComPrecoEVagas(listaResultados)
  end
end

R -> F: selecionarPerfil(idMotorista)
F -> S: obterPerfilPublico(idMotorista)
activate S
S -> RepoAt: buscarAtendimentosDoMotorista(idMotorista, StatusMotorista.VALIDADO)
activate RepoAt
RepoAt --> S: atendimentos
deactivate RepoAt
S -> RepoContrato: contarFamiliasAtendidas(idMotorista)
activate RepoContrato
RepoContrato --> S: totalClientes
deactivate RepoContrato
S --> F: PerfilMotoristaDTO(veiculo, totalClientes, horarios com preço e lotação)
deactivate S
F --> R: exibirPerfil(PerfilMotoristaDTO)

note right of RepoAt
  StatusMotorista.VALIDADO é condição obrigatória
  da consulta no repositório.
  As vagas são contadas por horário (atendimento).
end note
@enduml
```
## 🔴​Contratação:
![Contratação](https://raw.githubusercontent.com/wiki/Gut0oo/Smart_Van/imagens/seq-contratacao.png)

### ⚫Codigo do diagrama:
```
@startuml seq08-contratacao
title Enviar proposta de contratação e aceite pelo motorista
skinparam shadowing false
skinparam sequenceMessageAlign center

actor "Responsável" as R
participant "Front-end" as F
participant "ServicoContratacao" as S
participant "alunos :\nRepositorioResponsavelAluno" as RepoAluno
participant "atendimentos :\nRepositorioAtendimento" as RepoAt
participant "contratos :\nRepositorioContrato" as RepoCont
participant "ServicoMensalidade" as SM
participant "Serviço de\nNotificações" as N
actor "Motorista" as M

R -> F: preencherProposta(idAtendimento, idAluno, valorMensal?)
note right of F
  O valor vem preenchido com o preço
  do motorista para o horário e pode
  ser alterado pelo responsável (negociação).
end note
F -> S: criarProposta(idResponsavel, idAtendimento, idAluno, valorMensal)
activate S
S -> RepoAluno: verificarPropriedadeAluno(idResponsavel, idAluno)
activate RepoAluno
RepoAluno --> S: pertenceAoResponsavel : boolean
deactivate RepoAluno

alt pertenceAoResponsavel == false
  S --> F: lanca Excecao(SemPermissao)
  F --> R: exibirMensagem("Aluno não pertence ao responsável")
else pertence
  S -> RepoAt: travar(idAtendimento)
  activate RepoAt
  RepoAt --> S: atendimento (escola, preço, motorista)
  deactivate RepoAt

  alt aluno.escola != atendimento.escola
    S --> F: lanca Excecao(AlunoDeOutraEscola)
    F --> R: exibirMensagem("O aluno estuda em outra escola")
  else vagasRestantes(atendimento) <= 0
    S --> F: lanca Excecao(SemVagas)
    F --> R: exibirMensagem("O horário está sem vagas")
  else existePropostaPendente(idAluno, motorista)
    S --> F: lanca Excecao(PropostaDuplicada)
    F --> R: exibirMensagem("Já existe proposta pendente")
  else proposta permitida
    create participant "novoContrato : Contrato" as C
    S -> C: <<create>> Contrato(valorMensal ou preço do horário, StatusContrato.PENDENTE, aluno, responsavel, motorista, atendimento)
    S -> RepoCont: adicionar(novoContrato)
    activate RepoCont
    RepoCont --> S: contratoSalvo
    deactivate RepoCont
    S -> N: notificarNovaProposta(idMotorista, contratoSalvo.id)
    S --> F: ContratoDTO(PENDENTE)
    deactivate S
    F --> R: confirmarEnvioDaProposta()
  end
end

== Avaliação da Proposta ==

N -> M: entregarNotificacao()
M -> F: abrirProposta(idContrato)
F -> S: obterContrato(idContrato)
activate S
S --> F: ContratoDTO(aluno, enderecoAluno, escola, horário, valor proposto, preço do motorista)
deactivate S
F --> M: exibirProposta()

M -> F: avaliarProposta(idContrato, aceitou)
alt aceitou == true
  F -> S: aceitar(idMotorista, idContrato)
  activate S
  S -> RepoAt: travar(contrato.atendimento)
  S -> S: conferirVaga() e conferirAlunoSemContratoAtivo()
  alt sem vaga ou aluno já tem contrato ativo
    S --> F: lanca Excecao(SemVagas | AlunoJaTemContrato)
    F --> M: exibirMensagem()
  else aceite permitido
    S -> C: setStatus(StatusContrato.ATIVO)
    S -> C: setDataInicio(hoje ou encerramento do contrato anterior em aviso prévio)
    S -> RepoCont: atualizar(contrato)
    S -> N: notificarAceite(contrato.responsavel.id)
    S -> SM: <<evento>> ContratoAtivado(contrato.id)
    SM -> SM: gerarPrimeiraMensalidade(vence no dia do início)
    S --> F: ContratoDTO(ATIVO)
    F --> M: confirmarContratoAtivo()
  end
  deactivate S
else aceitou == false
  F -> S: recusar(idMotorista, idContrato)
  activate S
  S -> C: setStatus(StatusContrato.RECUSADO)
  S -> RepoCont: atualizar(contrato)
  S -> N: notificarRecusa(contrato.responsavel.id)
  S --> F: ContratoDTO(RECUSADO)
  deactivate S
  F --> M: confirmarRecusa()
end

note over S, RepoAt
  O atendimento é travado (lock pessimista) antes de
  contar as vagas, para dois aceites simultâneos
  não passarem da capacidade do veículo.
end note
@enduml
```

## 🔴​Geral Rota:
![Gerar rota](https://raw.githubusercontent.com/wiki/Gut0oo/Smart_Van/imagens/seq-gerar-rota.png)

### ⚫Codigo do diagrama:

```
@startuml seq10-gerar-rota
title Gerar rota do dia para os alunos atendidos
skinparam shadowing false
skinparam sequenceMessageAlign center

actor "Motorista" as M
participant "Front-end" as F
participant "ServicoRota" as S
participant "contratos :\nRepositorioContrato" as RepoContrato
participant "rotas :\nRepositorioRota" as RepoRota
participant "Serviço de Mapas\n(Google)" as MAPAS
participant "Serviço de\nNotificações" as N

M -> F: escolherRota(data, atendimento, tipo IDA|VOLTA, horarioSaida?)
F -> S: gerarRota(idMotorista, data, idAtendimento, tipo, horarioSaida)
activate S

S -> RepoContrato: alunosDaRota(idAtendimento, data)
activate RepoContrato
RepoContrato --> S: alunos (contratos ATIVOS, sem falta na data, sem encerrados nem futuros)
deactivate RepoContrato

alt alunos.isEmpty()
  S --> F: lanca Excecao(RotaSemAlunos)
  F --> M: exibirMensagem("Não há alunos para esta rota")
else motorista sem endereço de partida
  S --> F: lanca Excecao(EnderecoPartidaObrigatorio)
  F --> M: exibirMensagem("Cadastre o endereço de partida")
else há alunos
  S -> RepoRota: buscarPlanejada(idMotorista, data, tipo, idAtendimento)
  activate RepoRota
  RepoRota --> S: rotaExistente : Rota
  deactivate RepoRota

  alt rotaExistente com os mesmos alunos e sem pedido de outro horário ou veículo
    S --> F: RotaDTO(rotaExistente)
    F --> M: exibirRota(rotaExistente)
  else nova rota
    S -> S: IDA: partida → casas → escola | VOLTA: escola → casas → partida
    S -> MAPAS: geocodificar(endereços sem coordenadas)
    S -> MAPAS: otimizarRota(origem, casas, destino, horarioSaida)
    activate MAPAS
    MAPAS --> S: ordem das paradas, distância e tempo
    deactivate MAPAS
    create participant "novaRota : Rota" as R2
    S -> R2: <<create>> Rota(data, tipo, paradas)

    S -> S: horarioPrevisto de cada parada = saída + tempo acumulado
    S -> S: na IDA, verificar se a chegada passa do limite (início da aula - 15 min)
    S -> RepoRota: adicionar(novaRota)
    S -> N: notificarHorarioPrevisto(responsaveis dos alunos)
    opt chegada depois do limite
      S -> N: notificarMotorista(minutos a adiantar)
    end
    S --> F: RotaDTO(novaRota)
    deactivate S
    F --> M: exibirParadasNaOrdem()
  end
end

M -> F: abrirNoGoogleMaps()
F --> M: link do Google Maps saindo do endereço de partida do motorista
@enduml
```

## 🔴​Mesalidades:
![Mensalidades](https://raw.githubusercontent.com/wiki/Gut0oo/Smart_Van/imagens/seq-mensalidades.png)

### ⚫Codigo do diagrama:
```
@startuml seq11-mensalidades
title Gerar mensalidades e registrar pagamento
skinparam shadowing false
skinparam sequenceMessageAlign center

participant "Agendador" as AGENDA
participant "ServicoMensalidade" as S
participant "contratos :\nRepositorioContrato" as RepoContrato
participant "mensalidades :\nRepositorioMensalidade" as RepoMensalidade
participant "Serviço de\nNotificações" as N
actor "Motorista" as M
actor "Responsável" as R
participant "Front-end" as F

== Geração automática, todos os dias, sem interação de usuário ==

AGENDA -> S: gerarMensalidadesDoDia(hoje)
activate S
S -> RepoContrato: buscarPorStatus(StatusContrato.ATIVO)
activate RepoContrato
RepoContrato --> S: listaContratosAtivos : List<Contrato>
deactivate RepoContrato

loop para cada contrato em listaContratosAtivos
  S -> S: vencimento = dia do início do contrato no mês atual (último dia em mês mais curto)
  alt ainda não venceu ou contrato encerra até o vencimento
    S -> S: não gerar
  else mensalidade da competência já existe para o aluno
    S -> S: ignorarMensalidadeDuplicada()
  else gerar
    create participant "novaMensalidade : Mensalidade" as Mens
    S -> Mens: <<create>> Mensalidade(competenciaAtual, contrato.valorMensal, vencimento, StatusMensalidade.PENDENTE, contrato)
    S -> RepoMensalidade: adicionar(novaMensalidade)
    S -> N: notificarMensalidadeGerada(contrato.responsavel.id)
  end
end

S -> RepoMensalidade: buscarPendentesVencidas(hoje)
activate RepoMensalidade
RepoMensalidade --> S: vencidas : List<Mensalidade>
deactivate RepoMensalidade
loop para cada mensalidade vencida
  S -> Mens: setStatus(StatusMensalidade.ATRASADA)
  S -> N: notificarAtraso(responsavel.id)
end
S --> AGENDA: logGeracaoConcluida()
deactivate S

== Consulta e registro manual do pagamento ==

R -> F: consultarMensalidades()
F -> S: listarMensalidadesPorResponsavel(idResponsavel)
activate S
S -> RepoMensalidade: buscarPorResponsavelId(idResponsavel)
activate RepoMensalidade
RepoMensalidade --> S: listaMensalidades : List<Mensalidade>
deactivate RepoMensalidade
S --> F: ListaMensalidadesDTO
deactivate S
F --> R: exibirCompetenciasValoresESituacao(ListaMensalidadesDTO)

M -> F: registrarPagamento(idMensalidade)
F -> S: baixarMensalidade(idMensalidade, idMotorista)
activate S
S -> RepoMensalidade: travar(idMensalidade)
activate RepoMensalidade
RepoMensalidade --> S: mensalidade : Mensalidade
deactivate RepoMensalidade

S -> S: validarPropriedadeContrato(mensalidade.contrato, idMotorista)

alt mensalidade.status == StatusMensalidade.PAGA
  S --> F: lanca Excecao(MensalidadeJaPaga)
  F --> M: exibirMensagem("Mensalidade já consta como paga")
else baixa permitida (PENDENTE ou ATRASADA)
  S -> Mens: setStatus(StatusMensalidade.PAGA)
  S -> Mens: setDataPagamento(hoje)
  S -> RepoMensalidade: atualizar(mensalidade)
  S -> S: registrarLogAuditoria()
  S -> N: notificarPagamento(mensalidade.contrato.responsavel.id)
  S --> F: MensalidadePagaDTO
  deactivate S
  F --> M: confirmarRegistroPagamento()
end

note over AGENDA, S
  A primeira mensalidade é gerada no aceite do contrato.
  O sistema não processa pagamentos: o motorista
  registra que recebeu (baixa manual).
end note
@enduml
```
## 🔴​Cancelamento:
![Cancelamento](https://raw.githubusercontent.com/wiki/Gut0oo/Smart_Van/imagens/seq-cancelamento.png)

### ⚫Codigo do diagrama:
```
@startuml seq12-cancelamento
title Solicitar cancelamento de contrato até o próximo vencimento
skinparam shadowing false
skinparam sequenceMessageAlign center

actor "Solicitante\n(Responsável ou Motorista)" as SOL
participant "Front-end" as F
participant "ServicoCancelamento" as S
participant "contratos :\nRepositorioContrato" as RepoContrato
participant "mensalidades :\nRepositorioMensalidade" as RepoMensalidade
participant "Serviço de\nNotificações" as N
participant "Agendador" as AGENDA

SOL -> F: iniciarCancelamento(motivo)
F --> SOL: exibirAvisoDeEncerramentoNoProximoVencimento()
SOL -> F: confirmarCancelamento()

F -> S: solicitar(idSolicitante, idContrato, motivo)
activate S
S -> RepoContrato: travar(idContrato)
activate RepoContrato
RepoContrato --> S: contrato : Contrato
deactivate RepoContrato

alt solicitante não é parte do contrato
  S --> F: lanca Excecao(SemPermissao)
  F --> SOL: exibirMensagem("Operação não permitida")
else contrato.status != StatusContrato.ATIVO
  S --> F: lanca Excecao(ContratoNaoAtivo)
  F --> SOL: exibirMensagem("Contrato não pode ser cancelado")
else contrato.dataSolicitacaoCancelamento != null
  S --> F: lanca Excecao(CancelamentoJaSolicitado)
  F --> SOL: exibirMensagem("Solicitação anterior já registrada")
else solicitação válida
  S -> S: dataEfetiva = proximoVencimentoDepoisDe(hoje)

  S -> contrato: setDataSolicitacaoCancelamento(hoje)
  S -> contrato: setDataEncerramentoEfetivo(dataEfetiva)
  S -> contrato: setSolicitanteCancelamento(tipoSolicitante)
  S -> contrato: setMotivoCancelamento(motivo)

  note right of contrato
    O atributo status permanece como StatusContrato.ATIVO.
    Nenhum registro é excluído fisicamente.
  end note

  S -> RepoContrato: atualizar(contrato)
  S -> N: notificarCancelamentoSolicitado(idOutraParte, dataEfetiva)

  S --> F: ContratoDTO(cancelamento com dataEfetiva)
  deactivate S
  F --> SOL: confirmarSolicitacao(dataEfetiva)
end

== Até o próximo vencimento ==

note over S, RepoContrato
  O contrato segue ativo: rotas continuam sendo geradas
  e a mensalidade já paga cobre o período. No dia do
  encerramento, nenhuma mensalidade nova é gerada.
end note

== Encerramento automático na data efetiva ==

AGENDA -> S: encerrarVencidos(hoje)
activate S
S -> RepoContrato: idsAtivosComEncerramentoAte(hoje)
activate RepoContrato
RepoContrato --> S: contratosVencidos
deactivate RepoContrato

loop para cada contrato em contratosVencidos
  S -> RepoContrato: travar(contrato.id)
  S -> contrato: setStatus(StatusContrato.ENCERRADO)
  S -> RepoMensalidade: existePendenteOuAtrasada(contrato.id)
  activate RepoMensalidade
  RepoMensalidade --> S: temPendencia : boolean
  deactivate RepoMensalidade

  alt temPendencia
    S -> N: notificarEncerramentoComPendencia(contrato.partes)
  else sem pendência
    S -> N: notificarEncerramento(contrato.partes)
  end
end
S --> AGENDA: quantidadeEncerrados
deactivate S
@enduml
```
