# ➡️Diagramas de Sequências:
---

## 🔴​Buscar motorista:
<img width="1044" height="564" alt="image" src="https://github.com/user-attachments/assets/f8a4b772-7cc1-4238-8385-1ff02703c91d" />

### ⚫Codigo do diagrama:
```
@startuml seq07-buscar-motorista
title Buscar motoristas validados por escola ou cidade
skinparam shadowing false
skinparam sequenceMessageAlign center

actor "Responsável" as R
participant "Front-end" as F
participant "ServicoMotorista" as S
participant "responsaveis : RepositorioResponsavel" as RepoResp
participant "motoristas : RepositorioMotorista" as RepoMot
participant "contratos : RepositorioContrato" as RepoContrato

R -> F: preencherFiltrosBusca(escola, cidade, nome)
F -> S: buscarMotoristasValidados(idResponsavel, escola, cidade, nome)
activate S

S -> RepoResp: possuiAlunosCadastrados(idResponsavel)
activate RepoResp
RepoResp --> S: possuiAluno : boolean
deactivate RepoResp

alt possuiAluno == false
  S --> F: lanca Excecao(ResponsavelSemAlunoCadastrado)
  F --> R: solicitarCadastroDeAluno()
else possuiAluno == true
  S -> RepoMot: buscarPorFiltrosEStatus(escola, cidade, nome, StatusMotorista.VALIDADO)
  activate RepoMot
  RepoMot --> S: listaMotoristas : List<Motorista>
  deactivate RepoMot
  
  loop para cada motorista em listaMotoristas
    S -> RepoContrato: contarAtivosPorMotorista(motorista.id, StatusContrato.ATIVO)
    activate RepoContrato
    RepoContrato --> S: qtdContratosAtivos : Integer
    deactivate RepoContrato
    
    S -> S: calcularVagasRestantes(motorista.veiculo.capacidade, qtdContratosAtivos)
  end
  S --> F: listaResultados : List<MotoristaResumoDTO>
  deactivate S
  
  alt listaResultados.isEmpty()
    F --> R: exibirMensagem("Nenhum motorista encontrado para o filtro")
  else possui resultados
    F --> R: exibirListaMotoristas(listaResultados)
  end
end

R -> F: selecionarPerfil(idMotorista)
F -> S: obterPerfilPublico(idMotorista)
activate S
S -> RepoMot: buscarPorIdComVeiculoEEscolas(idMotorista)
activate RepoMot
RepoMot --> S: motorista : Motorista
deactivate RepoMot
S --> F: PerfilMotoristaDTO
deactivate S
F --> R: exibirPerfil(PerfilMotoristaDTO)

note right of RepoMot
  O parâmetro status = StatusMotorista.VALIDADO
  é condição obrigatória da consulta no repositório.
  É a barreira central do sistema.
end note
@enduml
```
## 🔴​Contratação:
<img width="1044" height="1044" alt="image" src="https://github.com/user-attachments/assets/ac1a0ea8-1a6d-4c5a-9ad1-6898fe19f724" />

### ⚫Codigo do diagrama:
```
@startuml seq08-contratacao
title Enviar proposta de contratação e aceite pelo motorista
skinparam shadowing false
skinparam sequenceMessageAlign center

actor "Responsável" as R
participant "Front-end" as F
participant "ServicoContrato" as S
participant "responsaveis :\nRepositorioResponsavel" as RepoResp
participant "motoristas :\nRepositorioMotorista" as RepoMot
participant "contratos :\nRepositorioContrato" as RepoCont
participant "Serviço de\nNotificações" as N
actor "Motorista" as M

R -> F: preencherProposta(idAluno, idMotorista, valorMensal, mensagem)
F -> S: criarProposta(idResponsavel, idMotorista, idAluno, valorMensal)
activate S
S -> RepoResp: verificarPropriedadeAluno(idResponsavel, idAluno)
activate RepoResp
RepoResp --> S: pertenceAoResponsavel (boolean)
deactivate RepoResp

alt pertenceAoResponsavel == false
  S --> F: lanca Excecao(AcessoNegado)
  F --> R: exibirMensagem("Aluno não pertence ao responsável")
else pertence
  S -> RepoMot: buscarPorId(idMotorista)
  activate RepoMot
  RepoMot --> S: motorista
  deactivate RepoMot
  
  S -> RepoCont: contarPorMotoristaEStatus(idMotorista, StatusContrato.ATIVO)
  activate RepoCont
  RepoCont --> S: qtdContratosAtivos
  deactivate RepoCont
  
  alt qtdContratosAtivos >= motorista.veiculo.capacidade
    S --> F: lanca Excecao(SemVagasDisponiveis)
    F --> R: exibirMensagem("O motorista está sem vagas")
  else vaga disponivel
    S -> RepoCont: existePropostaPendente(idAluno, idMotorista, StatusContrato.PENDENTE)
    activate RepoCont
    RepoCont --> S: existeDuplicidade (boolean)
    deactivate RepoCont
    
    alt existeDuplicidade == true
      S --> F: lanca Excecao(PropostaJaExistente)
      F --> R: exibirMensagem("Já existe proposta pendente")
    else proposta permitida
      create participant "novoContrato : Contrato" as C
      S -> C: <<create>> Contrato(valorMensal, StatusContrato.PENDENTE, idAluno, idResponsavel, idMotorista)
      
      S -> RepoCont: adicionar(novoContrato)
      activate RepoCont
      RepoCont --> S: contratoSalvo
      deactivate RepoCont
      
      S -> N: notificarNovaProposta(idMotorista, contratoSalvo.id)
      S --> F: PropostaCriadaDTO
      deactivate S
      F --> R: confirmarEnvioDaProposta()
    end
  end
end

== Avaliação da Proposta ==

N -> M: entregarNotificacao()
M -> F: acessarPropostasRecebidas()
F -> S: listarPropostasPendentes(idMotorista)
activate S
S -> RepoCont: buscarPorMotoristaEStatus(idMotorista, StatusContrato.PENDENTE)
activate RepoCont
RepoCont --> S: listaPropostas : List<Contrato>
deactivate RepoCont
S --> F: listaPropostasDTO
deactivate S
F --> M: exibirPropostas(listaPropostasDTO)

M -> F: avaliarProposta(idContrato, aceitou)
F -> S: processarDecisaoProposta(idContrato, aceitou)
activate S
S -> RepoCont: buscarPorId(idContrato)
activate RepoCont
RepoCont --> S: contratoPendente : Contrato
deactivate RepoCont

alt aceitou == true
  S -> RepoMot: buscarPorId(contratoPendente.motorista.id)
  activate RepoMot
  RepoMot --> S: motorista
  deactivate RepoMot
  
  S -> RepoCont: contarPorMotoristaEStatus(motorista.id, StatusContrato.ATIVO)
  activate RepoCont
  RepoCont --> S: qtdContratosAtivos
  deactivate RepoCont
  
  alt qtdContratosAtivos >= motorista.veiculo.capacidade
    S --> F: lanca Excecao(VagaOcupada)
    F --> M: exibirMensagem("A vaga foi ocupada por outro contrato")
  else vaga disponível
    S -> C: setStatus(StatusContrato.ATIVO)
    S -> C: setDataInicio(hoje)
    S -> RepoCont: atualizar(contratoPendente)
    S -> N: notificarAceite(contratoPendente.responsavel.id)
    S --> F: ContratoAtivoDTO
    F --> M: confirmarContratoAtivo()
  end
else aceitou == false
  S -> C: setStatus(StatusContrato.RECUSADO)
  S -> RepoCont: atualizar(contratoPendente)
  S -> N: notificarRecusa(contratoPendente.responsavel.id)
  S --> F: PropostaRecusadaDTO
  deactivate S
  F --> M: confirmarRecusa()
end
@enduml
```

## 🔴​Geral Rota:
<img width="1044" height="627" alt="image" src="https://github.com/user-attachments/assets/1ce1f128-5397-46e9-93f4-9c99c39c59ce" />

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
participant "faltas :\nRepositorioFalta" as RepoFalta
participant "rotas :\nRepositorioRota" as RepoRota
participant "Serviço de Mapas" as MAPAS
participant "Serviço de\nNotificações" as N

M -> F: acessarRotaDoDia()
F -> S: gerarRotaDoDia(idMotorista, dataHoje)
activate S

S -> RepoContrato: buscarPorMotoristaEStatus(idMotorista, StatusContrato.ATIVO)
activate RepoContrato
RepoContrato --> S: listaContratos : List<Contrato>
deactivate RepoContrato

alt listaContratos.isEmpty()
  S --> F: RotaVaziaDTO
  F --> M: exibirMensagem("Ausência de alunos para hoje")
else há contratos ativos
  S -> RepoFalta: buscarPorAlunosEData(listaContratos.map(c -> c.aluno), dataHoje)
  activate RepoFalta
  RepoFalta --> S: listaFaltas : List<Falta>
  deactivate RepoFalta
  
  S -> S: alunosConfirmados = removerParadasDispensadas(listaContratos, listaFaltas)

  S -> RepoRota: buscarPorMotoristaEData(idMotorista, dataHoje)
  activate RepoRota
  RepoRota --> S: rotaPersistida : Rota
  deactivate RepoRota

  alt rotaPersistida != null && isValidada(rotaPersistida, alunosConfirmados)
    S --> F: RotaDTO(rotaPersistida)
    F --> M: exibirRota(rotaPersistida)
  else recálculo necessário
    S -> MAPAS: solicitarOrdenacaoETempoEstimado(alunosConfirmados.map(a -> a.endereco))
    activate MAPAS
    alt serviço indisponível ou limite excedido
      MAPAS --> S: lanca Excecao(ServicoIndisponivel)
      deactivate MAPAS
      S -> S: listaParadas = ordenarPorProximidadeCEP(alunosConfirmados)
      
      create participant "novaRota : Rota" as R1
      S -> R1: <<create>> Rota(dataHoje, listaParadas, otimizada = false)
      
      S --> F: RotaDTO(novaRota, aviso = true)
      F --> M: exibirRotaComAvisoDeIndisponibilidade()
    else resposta obtida
      MAPAS --> S: paradasOtimizadas
      
      create participant "novaRota : Rota" as R2
      S -> R2: <<create>> Rota(dataHoje, paradasOtimizadas, otimizada = true)
      
      S -> RepoRota: adicionar(novaRota)
      activate RepoRota
      RepoRota --> S: rotaSalva
      deactivate RepoRota
      
      S -> N: notificarTempoEstimado(rotaSalva.paradas, responsaveis)
      S --> F: RotaDTO(rotaSalva)
      deactivate S
      F --> M: exibirParadasNaOrdem(alunosAusentesDestacados = true)
    end
  end
end
@enduml
```

## 🔴​Mesalidades:
<img width="1044" height="854" alt="image" src="https://github.com/user-attachments/assets/c2680d3f-656f-4e9d-ad49-4c0291ff0993" />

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

== Geração automática, sem interação de usuário ==

AGENDA -> S: gerarMensalidadesDoMes(competenciaAtual)
activate S
S -> RepoContrato: buscarPorStatus(StatusContrato.ATIVO)
activate RepoContrato
RepoContrato --> S: listaContratosAtivos : List<Contrato>
deactivate RepoContrato

loop para cada contrato em listaContratosAtivos
  S -> RepoMensalidade: existePorContratoECompetencia(contrato.id, competenciaAtual)
  activate RepoMensalidade
  RepoMensalidade --> S: mensalidadeExiste : boolean
  deactivate RepoMensalidade
  
  alt mensalidadeExiste == true
    S -> S: ignorarMensalidadeDuplicada()
  else mensalidadeExiste == false
    create participant "novaMensalidade : Mensalidade" as Mens
    S -> Mens: <<create>> Mensalidade(competenciaAtual, contrato.valorMensal, vencimentoCalculado, StatusMensalidade.PENDENTE, contrato)
    
    S -> RepoMensalidade: adicionar(novaMensalidade)
    activate RepoMensalidade
    RepoMensalidade --> S: mensalidadeSalva
    deactivate RepoMensalidade
    
    S -> N: notificarAvisoVencimento(contrato.responsavel.id, mensalidadeSalva.id)
  end
end
S --> AGENDA: logGeracaoConcluida()
deactivate S

== Consulta e baixa manual ==

R -> F: consultarMensalidades()
F -> S: listarMensalidadesPorResponsavel(idResponsavel)
activate S
S -> RepoMensalidade: buscarPorResponsavelId(idResponsavel)
activate RepoMensalidade
RepoMensalidade --> S: listaMensalidades : List<Mensalidade>
deactivate RepoMensalidade
S --> F: ListaMensalidadesDTO
deactivate S
F --> R: exibirCompetenciasEValores(ListaMensalidadesDTO)

M -> F: registrarPagamento(idMensalidade)
F -> S: baixarMensalidade(idMensalidade, idMotorista)
activate S
S -> RepoMensalidade: buscarPorId(idMensalidade)
activate RepoMensalidade
RepoMensalidade --> S: mensalidade : Mensalidade
deactivate RepoMensalidade

S -> S: validarPropriedadeContrato(mensalidade.contrato, idMotorista)

alt mensalidade.status == StatusMensalidade.PAGA
  S --> F: lanca Excecao(MensalidadeJaQuitada)
  F --> M: exibirMensagem("Mensalidade já consta como paga")
else baixa permitida
  S -> Mens: setStatus(StatusMensalidade.PAGA)
  S -> Mens: setDataPagamento(hoje)
  S -> RepoMensalidade: atualizar(mensalidade)
  
  S -> S: registrarLogAuditoria()
  S -> N: notificarBaixaPagamento(mensalidade.contrato.responsavel.id, mensalidade.id)
  
  S --> F: MensalidadePagaDTO
  deactivate S
  F --> M: confirmarRegistroPagamento()
end

note over AGENDA, S
  O fluxo de geração automática ocorre sem ator
  humano e sem requisição HTTP. O gatilho é
  temporal, operando diretamente nas coleções de domínio.
end note
@enduml
```
## 🔴​Cancelamento:
<img width="1044" height="822" alt="image" src="https://github.com/user-attachments/assets/2537d1d5-b0ac-48ba-a6ac-847deaad4379" />

### ⚫Codigo do diagrama:
```
@startuml seq12-cancelamento
title Solicitar cancelamento de contrato com aviso prévio
skinparam shadowing false
skinparam sequenceMessageAlign center

actor "Solicitante\n(Responsável ou Motorista)" as SOL
participant "Front-end" as F
participant "ServicoContrato" as S
participant "contratos :\nRepositorioContrato" as RepoContrato
participant "mensalidades :\nRepositorioMensalidade" as RepoMensalidade
participant "Serviço de\nNotificações" as N
participant "Agendador" as AGENDA

SOL -> F: iniciarCancelamento(motivo)
F --> SOL: exibirDataEncerramentoEConfirmacao()
SOL -> F: confirmarCancelamento()

F -> S: registrarSolicitacaoCancelamento(idContrato, idSolicitante, tipoSolicitante, motivo)
activate S
S -> RepoContrato: buscarPorId(idContrato)
activate RepoContrato
RepoContrato --> S: contrato : Contrato
deactivate RepoContrato

S -> S: validarParticipacaoNoContrato(contrato, idSolicitante)
alt solicitante não é parte do contrato
  S --> F: lanca Excecao(AcessoNegado)
  F --> SOL: exibirMensagem("Operação não permitida")
else contrato.status != StatusContrato.ATIVO
  S --> F: lanca Excecao(ContratoNaoAtivo)
  F --> SOL: exibirMensagem("Contrato não pode ser cancelado")
else contrato.dataSolicitacaoCancelamento != null
  S --> F: lanca Excecao(CancelamentoJaSolicitado)
  F --> SOL: exibirMensagem("Solicitação anterior já registrada")
else solicitação válida
  S -> S: dataEfetiva = calcularAvisoPrevio(hoje, 30 dias)
  
  S -> contrato: setDataSolicitacaoCancelamento(hoje)
  S -> contrato: setDataEncerramentoEfetivo(dataEfetiva)
  S -> contrato: setSolicitanteCancelamento(tipoSolicitante)
  S -> contrato: setMotivoCancelamento(motivo)
  
  note right of contrato
    O atributo status permanece como StatusContrato.ATIVO.
    Nenhum registro é excluído fisicamente.
  end note
  
  S -> RepoContrato: atualizar(contrato)
  S -> S: registrarLogAuditoria()
  S -> N: notificarAvisoPrevio(idOutraParte, dataEfetiva)
  
  S --> F: CancelamentoSolicitadoDTO(dataEfetiva)
  deactivate S
  F --> SOL: confirmarSolicitacao(dataEfetiva)
end

== Durante os 30 dias seguintes ==

note over S, RepoContrato
  O contrato segue ativo: rotas continuam
  sendo geradas e mensalidades continuam
  sendo emitidas normalmente nas respectivas rotinas.
end note

== Encerramento automático na data efetiva ==

AGENDA -> S: processarEncerramentosEfetivos(hoje)
activate S
S -> RepoContrato: buscarParaEncerramento(hoje, StatusContrato.ATIVO)
activate RepoContrato
RepoContrato --> S: contratosVencidos : List<Contrato>
deactivate RepoContrato

loop para cada contrato em contratosVencidos
  S -> contrato: setStatus(StatusContrato.ENCERRADO)
  
  S -> RepoMensalidade: buscarPorContratoEStatus(contrato.id, StatusMensalidade.PENDENTE)
  activate RepoMensalidade
  RepoMensalidade --> S: mensalidadesPendentes : List<Mensalidade>
  deactivate RepoMensalidade
  
  opt !mensalidadesPendentes.isEmpty()
    S -> N: notificarPendenciasFinanceiras(contrato.partes, mensalidadesPendentes)
  end
  
  S -> RepoContrato: atualizar(contrato)
  S -> N: notificarEncerramento(contrato.partes)
  S -> S: registrarLogAuditoria()
end
S --> AGENDA: logProcessamentoConcluido()
deactivate S
@enduml
```