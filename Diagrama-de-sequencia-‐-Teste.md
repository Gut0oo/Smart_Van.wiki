Diagramas:
@startuml seq01-criar-conta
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


<img width="1109" height="898" alt="image" src="https://github.com/user-attachments/assets/52224a8d-063b-43ca-9f62-37e8f401f372" />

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


<img width="1538" height="829" alt="image" src="https://github.com/user-attachments/assets/dd088f0d-ced9-43d2-ab87-80ea82292473" />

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

<img width="1870" height="854" alt="image" src="https://github.com/user-attachments/assets/76f8d955-f3f7-46d3-8e4a-ef53f2daca4c" />
<img width="1617" height="856" alt="image" src="https://github.com/user-attachments/assets/f536387a-20d8-4280-b87a-7ad6b9e712fd" />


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

<img width="1568" height="906" alt="image" src="https://github.com/user-attachments/assets/ea12935f-630a-4b07-837f-a0f3a3c58d25" />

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

<img width="1746" height="598" alt="image" src="https://github.com/user-attachments/assets/b19b1cfc-70e6-42b8-9489-b68b3e1fec15" />
<img width="1734" height="817" alt="image" src="https://github.com/user-attachments/assets/e1fe76b9-2436-4ea3-bef9-fd03b3338ee1" />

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

<img width="1876" height="845" alt="image" src="https://github.com/user-attachments/assets/422fe649-82e5-4471-9200-b5b7cacd2fb9" />

<img width="1889" height="597" alt="image" src="https://github.com/user-attachments/assets/3b51e714-0f2e-46ef-adeb-2c5093146fea" />
