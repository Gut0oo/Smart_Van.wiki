![Diagrama Entidade-Relacionamento](https://raw.githubusercontent.com/wiki/Gut0oo/Smart_Van/imagens/der.png)

## 🔴​Código do diagrama entidade-relacionamento:
```
@startuml der
title
Diagrama Entidade-Relacionamento - Smart Van (PostgreSQL)
<size:6> </size>
<size:6> </size>
end title
hide circle
hide empty members
skinparam linetype ortho
skinparam shadowing false
skinparam defaultFontSize 12
skinparam class {
  BackgroundColor #F4F4F4
  BorderColor #666666
  HeaderBackgroundColor #E2E2E2
}

entity "usuarios" as usuarios {
  * usuario_id : bigint <<PK>>
  --
  * email : varchar <<UK>>
  * senha_hash : varchar
  * nome : varchar
  * cpf : varchar(11) <<UK>>
  * telefone : varchar(20)
  * tipo : varchar(30)
  * status : varchar(30)
  * data_criacao : timestamp
  ultimo_acesso : timestamp
}

entity "responsaveis" as responsaveis {
  * usuario_id : bigint <<PK, FK>>
  --
  endereco_id : bigint <<FK>>
}

entity "motoristas" as motoristas {
  * usuario_id : bigint <<PK, FK>>
  --
  * status_validacao : varchar(30)
  endereco_partida_id : bigint <<FK>>
}

entity "administradores" as administradores {
  * usuario_id : bigint <<PK, FK>>
}

entity "enderecos" as enderecos {
  * endereco_id : bigint <<PK>>
  --
  * logradouro : varchar
  * numero : varchar(20)
  complemento : varchar(100)
  * bairro : varchar(100)
  * cidade : varchar(100)
  * uf : varchar(2)
  * cep : varchar(8)
  latitude : numeric(10,7)
  longitude : numeric(10,7)
}

entity "escolas" as escolas {
  * escola_id : bigint <<PK>>
  --
  * endereco_id : bigint <<FK>>
  * nome : varchar
  telefone : varchar(20)
}

entity "alunos" as alunos {
  * aluno_id : bigint <<PK>>
  --
  escola_id : bigint <<FK>>
  * nome : varchar
  * data_nascimento : date
  serie : varchar(30)
}

entity "responsaveis_alunos" as responsaveis_alunos {
  * responsavel_id : bigint <<PK, FK>>
  * aluno_id : bigint <<PK, FK>>
  --
  * parentesco : varchar(30)
  * status_vinculo : varchar(30)
  * acompanha_rota : boolean
}

entity "alunos_enderecos" as alunos_enderecos {
  * aluno_id : bigint <<PK, FK>>
  * endereco_id : bigint <<PK, FK>>
  --
  * tipo : varchar(30)
  * principal : boolean
}

entity "veiculos" as veiculos {
  * veiculo_id : bigint <<PK>>
  --
  * motorista_id : bigint <<FK>>
  * placa : varchar(7) <<UK>>
  * modelo : varchar(100)
  * ano : integer
  * capacidade : integer
  * tipo : varchar(30)
}

entity "atendimentos" as atendimentos {
  * atendimento_id : bigint <<PK>>
  --
  * motorista_id : bigint <<FK>>
  * escola_id : bigint <<FK>>
  * horario_inicio_aula : time
  * horario_saida_motorista : time
  horario_saida_escola : time
  valor_mensal : numeric(10,2)
}

entity "contratos" as contratos {
  * contrato_id : bigint <<PK>>
  --
  * responsavel_id : bigint <<FK>>
  * motorista_id : bigint <<FK>>
  * aluno_id : bigint <<FK>>
  atendimento_id : bigint <<FK>>
  * valor_mensal : numeric(10,2)
  * data_inicio : date
  * status : varchar(30)
  data_solicitacao_cancelamento : date
  data_encerramento_efetivo : date
  solicitante_cancelamento : varchar(30)
  motivo_cancelamento : text
}

entity "mensalidades" as mensalidades {
  * mensalidade_id : bigint <<PK>>
  --
  * contrato_id : bigint <<FK>>
  * competencia : date
  * valor : numeric(10,2)
  * vencimento : date
  * status : varchar(30)
  data_pagamento : date
  ..
  UK (contrato_id, competencia)
}

entity "faltas" as faltas {
  * falta_id : bigint <<PK>>
  --
  * aluno_id : bigint <<FK>>
  * data_falta : date
  motivo : text
  * data_registro : timestamp
  ..
  UK (aluno_id, data_falta)
}

entity "rotas" as rotas {
  * rota_id : bigint <<PK>>
  --
  * motorista_id : bigint <<FK>>
  * veiculo_id : bigint <<FK>>
  * escola_id : bigint <<FK>>
  atendimento_id : bigint <<FK>>
  * data_rota : date
  * tipo : varchar(30)
  * status : varchar(30)
  horario_inicio : time
  horario_fim : time
  tempo_estimado_minutos : integer
  distancia_km : numeric(10,2)
  minutos_acima_teto : integer
  * otimizada : boolean
  polyline : text
}

entity "paradas_rota" as paradas_rota {
  * parada_id : bigint <<PK>>
  --
  * rota_id : bigint <<FK>>
  aluno_id : bigint <<FK>>
  * endereco_id : bigint <<FK>>
  * ordem : integer
  horario_previsto : time
  horario_realizado : time
  * tipo_parada : varchar(30)
  ..
  UK (rota_id, ordem)
}

entity "notificacoes" as notificacoes {
  * notificacao_id : bigint <<PK>>
  --
  * usuario_id : bigint <<FK>>
  * tipo : varchar(40)
  * titulo : varchar(120)
  * mensagem : text
  referencia_id : bigint
  * lida : boolean
  * data_criacao : timestamp
}

entity "validacoes" as validacoes {
  * validacao_id : bigint <<PK>>
  --
  * administrador_id : bigint <<FK>>
  * motorista_id : bigint <<FK>>
  * data_validacao : timestamp
  * decisao : varchar(30)
  parecer : text
}

entity "documentos" as documentos {
  * documento_id : bigint <<PK>>
  --
  * motorista_id : bigint <<FK>>
  veiculo_id : bigint <<FK>>
  * tipo : varchar(30)
  * chave_arquivo : varchar
  * data_envio : timestamp
  validade : date
  * status : varchar(30)
  motivo_recusa : text
}

entity "auditorias" as auditorias {
  * auditoria_id : bigint <<PK>>
  --
  usuario_id : bigint
  * acao : varchar(60)
  * entidade : varchar(60)
  * entidade_id : bigint
  detalhes : text
  * data_registro : timestamp
}

usuarios ||--o| responsaveis
usuarios ||--o| motoristas
usuarios ||--o| administradores
usuarios ||--o{ notificacoes

enderecos |o--o{ responsaveis
enderecos |o--o{ motoristas : partida
enderecos ||--o{ escolas
enderecos ||--o{ alunos_enderecos
enderecos ||--o{ paradas_rota

escolas |o--o{ alunos
escolas ||--o{ atendimentos
escolas ||--o{ rotas

responsaveis ||--o{ responsaveis_alunos
alunos ||--o{ responsaveis_alunos
alunos ||--o{ alunos_enderecos
alunos ||--o{ faltas
alunos ||--o{ contratos
alunos |o--o{ paradas_rota

motoristas ||--o{ veiculos
motoristas ||--o{ atendimentos
motoristas ||--o{ contratos
motoristas ||--o{ rotas
motoristas ||--o{ validacoes
motoristas ||--o{ documentos
administradores ||--o{ validacoes

responsaveis ||--o{ contratos
atendimentos |o--o{ contratos
contratos ||--o{ mensalidades

veiculos ||--o{ rotas
veiculos |o--o{ documentos
atendimentos |o--o{ rotas
rotas ||--o{ paradas_rota

legend right
  <b>Legenda</b>
  * campo obrigatório (NOT NULL)
  PK chave primária · FK chave estrangeira · UK valor único
  usuarios usa herança JOINED: responsaveis, motoristas e
  administradores compartilham o mesmo usuario_id.
  documentos fica no banco, mas o envio de documentos
  não foi implementado nesta versão.
  auditorias guarda o usuario_id sem chave estrangeira.
endlegend
@enduml
```

## 🔴​Observações:
- Banco **PostgreSQL**, com o schema criado e atualizado pelo Hibernate (JPA) a partir das entidades do back-end.
- `usuarios` usa herança **JOINED**: `responsaveis`, `motoristas` e `administradores` têm o mesmo `usuario_id` da tabela `usuarios`.
- `atendimentos` são os horários que o motorista atende em cada escola, com o preço (`valor_mensal`); contratos e rotas apontam para eles.
- `responsaveis_alunos` e `alunos_enderecos` são tabelas de ligação (chave primária composta).
- `mensalidades`, `faltas` e `paradas_rota` têm restrições de valor único para impedir duplicidade.
- `documentos` existe no banco, mas o envio de documentos não foi implementado nesta versão.
