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
