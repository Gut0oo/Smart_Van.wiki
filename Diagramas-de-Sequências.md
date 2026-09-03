# ➡️Diagramas de Sequências:
---

## 🔴​Criar Conta:
<img width="1158" height="961" alt="image" src="https://github.com/user-attachments/assets/b486f33d-6354-4497-b629-6f3fc1068474" />


### ⚫Codigo do diagrama:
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

## 🔴​Autenticar

### ⚫Codigo do diagrama:

## 🔴​Cadastro motorista:

### ⚫Codigo do diagrama:

## 🔴​Enviar documentos:

### ⚫Codigo do diagrama:

## 🔴​Validar motorista:

### ⚫Codigo do diagrama:

## 🔴​Cadastro responsavel aluno:

### ⚫Codigo do diagrama:

## 🔴​Buscar motorista:

### ⚫Codigo do diagrama:

## 🔴​Contratação:

### ⚫Codigo do diagrama:

## 🔴​Registrar falta:

### ⚫​Codigo do diagrama:

## 🔴​Geral nota:

### ⚫Codigo do diagrama:

## 🔴​Mesalidades:

### ⚫Codigo do diagrama:

## 🔴​Cancelamento:

### ⚫Codigo do diagrama: