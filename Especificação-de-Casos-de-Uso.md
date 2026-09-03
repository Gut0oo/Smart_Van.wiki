[Acesse Aqui](https://mackenzie365-my.sharepoint.com/:x:/g/personal/10436776_mackenzista_com_br/IQAu1X3s_vRpTJ6u9HaW-xa0AXGRZVAzVpAp9673YIUgpBc?email=gustavomelo.silva%40mackenzista.com.br&e=H1dQhZ)


# 🔹Especificação UC01

| Campo | Descrição |
|---|---|
| **Identificador** | UC01 |
| **Nome** | Autenticar no sistema |
| **Atores** | Usuário |
| **Sumário** | O sistema deve permitir que usuários cadastrados realizem autenticação para acessar as funcionalidades disponíveis de acordo com seu perfil. |
| **Pré-condição** | O usuário deve possuir cadastro no sistema. |
| **Pós-condição** | O usuário é autenticado e pode acessar as funcionalidades permitidas para seu perfil. |
| **Pontos de Inclusão** | - |
| **Pontos de Extensão** | - |

## Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| **1.** Usuário informa e-mail e senha. | |
| | **2.** Sistema valida as credenciais informadas. |
| | **3.** Sistema identifica o perfil do usuário. |
| | **4.** Sistema permite o acesso às funcionalidades correspondentes ao perfil. |

## Fluxo Alternativo: Credenciais Inválidas

| Ações do Ator | Ações do Sistema |
|---|---|
| | **2.1.** Sistema identifica que as credenciais são inválidas. |
| | **2.2.** Sistema informa ao usuário que o e-mail ou senha está incorreto. |
| | **2.3.** Retorna ao passo 1. |

---

# 🔹Especificação UC02

| Especificação de caso de uso                |                                                                             |
| ------------------------------------------- | --------------------------------------------------------------------------- |
| Identificador                               | UC02                                                                        |
| Nome                                        | Editar perfil                                                               |
| Atores                                      | Usuário                                                                     |
| Sumário                                     | O usuário deve poder consultar e alterar seus dados cadastrais no sistema. |
| Pré-condição                                | O usuário deve estar autenticado.                                           |
| Pós-condição                                | Os dados alterados são atualizados no sistema.                              |
| Pontos de Inclusão                          | -                                                                           |
| Pontos de Extensão                          | -                                                                           |

### Fluxo Principal

| Ações do Ator                               | Ações do Sistema                                                            |
| ------------------------------------------- | --------------------------------------------------------------------------- |
| 1. Usuário acessa a opção de editar perfil. |                                                                             |
|                                             | 2. Sistema apresenta os dados cadastrados.                                  |
| 3. Usuário altera os dados desejados.       |                                                                             |
| 4. Usuário confirma a alteração.            |                                                                             |
|                                             | 5. Sistema valida os dados informados.                                      |
|                                             | 6. Sistema salva as alterações.                                             |
|                                             | 7. Sistema informa que o perfil foi atualizado.                             |

### Fluxo Alternativo: Dados inválidos

| Ações do Ator | Ações do Sistema                                               |
| ------------- | -------------------------------------------------------------- |
|               | 5.1. Sistema identifica dados inválidos ou incompletos.        |
|               | 5.2. Sistema informa os dados que precisam ser corrigidos.    |
|               | 5.3. Retorna ao passo 3.                                      |

---

# 🔹Especificação UC03

| Especificação de caso de uso |                                                                                                            |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------- |
| **Identificador**            | UC03                                                                                                       |
| **Nome**                     | Cadastro de responsável                                                                                    |
| **Atores**                   | Responsável                                                                                                |
| **Sumário**                  | O sistema deve permitir que o responsável realize seu cadastro e mantenha seus dados pessoais atualizados. |
| **Pré-condição**             | Para inclusão, o responsável não deve possuir cadastro; para alteração, deve estar autenticado.            |
| **Pós-condição**             | O cadastro do responsável é criado ou atualizado.                                                          |
| **Pontos de Inclusão**       | -                                                                                                          |
| **Pontos de Extensão**       | -                                                                                                          |

### Fluxo Principal

| Ações do Ator                               | Ações do Sistema                                                        |
| -------------------------------------------- | ----------------------------------------------------------------------- |
| 1. Responsável acessa o cadastro.            |                                                                         |
|                                              | 2. Sistema apresenta formulário de cadastro.                            |
| 3. Responsável informa seus dados pessoais.  |                                                                         |
| 4. Responsável confirma o cadastro.          |                                                                         |
|                                              | 5. Sistema valida os dados informados.                                 |
|                                              | 6. Sistema registra o cadastro do responsável.                          |
|                                              | 7. Sistema confirma o cadastro.                                         |

### Fluxo Alternativo: Dados já cadastrados

| Ações do Ator | Ações do Sistema                                                                  |
| ------------- | --------------------------------------------------------------------------------- |
|               | 5.1. Sistema identifica que o CPF ou e-mail já está cadastrado.                   |
|               | 5.2. Sistema informa que já existe um cadastro para os dados informados.          |
|               | 5.3. Caso de uso é encerrado.                                                    |

---

# 🔹Especificação UC04

| Especificação de caso de uso |                                                                                                                                    |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| **Identificador**            | UC04                                                                                                                               |
| **Nome**                     | Cadastro de filho                                                                                                                 |
| **Atores**                   | Responsável                                                                                                                        |
| **Sumário**                  | O sistema deve permitir que o responsável cadastre e mantenha os dados dos filhos que utilizarão o serviço de transporte escolar. |
| **Pré-condição**             | O responsável deve estar autenticado e possuir cadastro.                                                                           |
| **Pós-condição**             | Os dados do filho são registrados ou atualizados.                                                                                  |
| **Pontos de Inclusão**       | -                                                                                                                                  |
| **Pontos de Extensão**       | -                                                                                                                                  |

### Fluxo Principal

| Ações do Ator                                                                      | Ações do Sistema                                                                                                                   |
| ----------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| 1. Responsável acessa o cadastro de filhos.                                         |                                                                                                                                    |
|                                                                                     | 2. Sistema apresenta os filhos já cadastrados e a opção de adicionar filho.                                                        |
| 3. Responsável seleciona a opção para cadastrar filho.                              |                                                                                                                                    |
|                                                                                     | 4. Sistema apresenta o formulário.                                                                                                 |
| 5. Responsável informa nome, data de nascimento, série e demais dados solicitados.  |                                                                                                                                    |
| 6. Responsável confirma cadastro.                                                   |                                                                                                                                    |
|                                                                                     | 7. Sistema valida e registra os dados.                                                                                              |
|                                                                                     | 8. Sistema confirma o cadastro do filho.                                                                                            |

### Fluxo Alternativo: Dados inválidos

| Ações do Ator | Ações do Sistema                                                      |
| ------------- | --------------------------------------------------------------------- |
|               | 7.1. Sistema identifica informações inválidas ou incompletas.         |
|               | 7.2. Sistema solicita a correção dos dados.                           |
|               | 7.3. Retorna ao passo 5.                                              |

---

# 🔹Especificação UC05

| Especificação de caso de uso |                                                                                                                                        |
| ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| **Identificador**            | UC05                                                                                                                                   |
| **Nome**                     | Buscar motorista                                                                                                                       |
| **Atores**                   | Responsável                                                                                                                            |
| **Sumário**                  | O responsável deve poder pesquisar motoristas disponíveis para transporte escolar utilizando filtros como escola, localização ou nome. |
| **Pré-condição**             | O responsável deve estar autenticado e possuir cadastro.                                                                               |
| **Pós-condição**             | O sistema apresenta os motoristas que correspondem aos critérios informados.                                                           |
| **Pontos de Inclusão**       | -                                                                                                                                      |
| **Pontos de Extensão**       | -                                                                                                                                      |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
| --- | --- |
| 1. Responsável acessa a busca de motoristas. | |
| | 2. Sistema apresenta os filtros disponíveis. |
| 3. Responsável informa os critérios de busca. | |
| 4. Responsável solicita a pesquisa. | |
| | 5. Sistema pesquisa os motoristas disponíveis e validados. |
| | 6. Sistema apresenta os motoristas encontrados. |
| 7. Responsável seleciona um motorista para consultar seus dados. | |
| | 8. Sistema apresenta as informações disponíveis do motorista. |

### Fluxo Alternativo: Nenhum motorista encontrado

| Ações do Ator | Ações do Sistema |
| --- | --- |
| | 5.1. Sistema não encontra motoristas compatíveis com os filtros. |
| | 5.2. Sistema informa que nenhum motorista foi encontrado. |

---

# 🔹Especificação UC06

| Especificação de caso de uso |                                                                                                           |
| ---------------------------- | --------------------------------------------------------------------------------------------------------- |
| **Identificador**            | UC06                                                                                                      |
| **Nome**                     | Contratar motorista                                                                                       |
| **Atores**                   | Responsável, Motorista                                                                                    |
| **Sumário**                  | O responsável deve poder solicitar a contratação de um motorista para realizar o transporte de seu filho. |
| **Pré-condição**             | O responsável e o motorista devem estar cadastrados; o motorista deve estar validado.                    |
| **Pós-condição**             | A contratação é registrada conforme a proposta aceita pelas partes.                                       |
| **Pontos de Inclusão**       | UC07 - Negociar proposta                                                                                  |
| **Pontos de Extensão**       | -                                                                                                         |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
| --- | --- |
| 1. Responsável seleciona um motorista. | |
| 2. Responsável solicita a contratação. | |
| | 3. Sistema inicia o processo de negociação da proposta. |
| | 4. Sistema registra a proposta acordada. |
| 5. Motorista aceita a contratação. | |
| | 6. Sistema registra a contratação. |
| | 7. Sistema cria o contrato entre responsável, motorista e aluno. |
| | 8. Sistema informa que a contratação foi realizada. |

### Fluxo Alternativo: Motorista recusa

| Ações do Ator | Ações do Sistema |
| --- | --- |
| 5. Motorista recusa a contratação. | |
| | 5.1. Sistema registra a recusa. |
| | 5.2. Sistema informa ao responsável que a contratação não foi realizada. |

---

# 🔹Especificação UC07

| Especificação de caso de uso |                                                                                                                             |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| **Identificador**            | UC07                                                                                                                        |
| **Nome**                     | Negociar proposta                                                                                                           |
| **Atores**                   | Responsável, Motorista                                                                                                      |
| **Sumário**                  | O sistema deve permitir que o responsável e o motorista definam as condições da contratação do serviço de transporte escolar. |
| **Pré-condição**             | Deve existir uma solicitação de contratação.                                                                                |
| **Pós-condição**             | Uma proposta é aceita ou recusada.                                                                                          |
| **Pontos de Inclusão**       | -                                                                                                                           |
| **Pontos de Extensão**       | -                                                                                                                           |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
| --- | --- |
| 1. Responsável apresenta uma proposta ao motorista. | |
| | 2. Sistema registra a proposta. |
| | 3. Sistema notifica o motorista. |
| 4. Motorista analisa a proposta. | |
| 5. Motorista aceita ou apresenta uma contraproposta. | |
| | 6. Sistema registra a resposta. |
| | 7. Caso exista acordo, o sistema disponibiliza a contratação para confirmação. |

### Fluxo Alternativo: Contraproposta

| Ações do Ator | Ações do Sistema |
| --- | --- |
| 5. Motorista apresenta uma contraproposta. | |
| | 5.1. Sistema registra a contraproposta e notifica o responsável. |
| 5.2. Responsável analisa a contraproposta. | |
| | 5.3. O processo continua até que uma proposta seja aceita ou recusada. |

---

# 🔹Especificação UC08

| Especificação de caso de uso |                                                                                                                                                       |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Identificador**            | UC08                                                                                                                                                  |
| **Nome**                     | Registrar falta                                                                                                                                       |
| **Atores**                   | Responsável                                                                                                                                           |
| **Sumário**                  | O responsável deve poder registrar no calendário uma falta do aluno em determinado dia, informando ao motorista que o transporte não será necessário. |
| **Pré-condição**             | O responsável deve estar autenticado e possuir contrato ativo.                                                                                        |
| **Pós-condição**             | A falta é registrada no calendário do aluno e fica disponível para consulta do motorista.                                                             |
| **Pontos de Inclusão**       | -                                                                                                                                                     |
| **Pontos de Extensão**       | -                                                                                                                                                     |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
| --- | --- |
| 1. Responsável acessa o calendário do filho. | |
| | 2. Sistema apresenta o calendário. |
| 3. Responsável seleciona a data da falta. | |
| 4. Responsável informa o motivo, se necessário. | |
| 5. Responsável confirma o registro. | |
| | 6. Sistema registra a falta. |
| | 7. Sistema disponibiliza a informação para o motorista. |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
| --- | --- |
| | |

---

# 🔹Especificação UC09

| Especificação de caso de uso |                                                                                                               |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------- |
| **Identificador**            | UC09                                                                                                          |
| **Nome**                     | Consultar mensalidade                                                                                         |
| **Atores**                   | Responsável                                                                                                   |
| **Sumário**                  | O responsável deve poder consultar os valores e a situação das mensalidades referentes ao serviço contratado. |
| **Pré-condição**             | O responsável deve estar autenticado e possuir contrato.                                                      |
| **Pós-condição**             | As informações das mensalidades são apresentadas ao responsável.                                              |
| **Pontos de Inclusão**       | -                                                                                                             |
| **Pontos de Extensão**       | -                                                                                                             |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
| --- | --- |
| 1. Responsável acessa a área financeira. | |
| | 2. Sistema apresenta as mensalidades do contrato. |
| 3. Responsável seleciona uma mensalidade. | |
| | 4. Sistema apresenta valor, competência, vencimento e status do pagamento. |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
| --- | --- |
| | |

---

# 🔹Especificação UC10

| Especificação de caso de uso |                                                                                      |
| ---------------------------- | ------------------------------------------------------------------------------------ |
| **Identificador**            | UC10                                                                                 |
| **Nome**                     | Pagar mensalidade                                                                    |
| **Atores**                   | Responsável, Gateway de Pagamento                                                    |
| **Sumário**                  | O responsável deve poder realizar o pagamento de uma mensalidade através do sistema. |
| **Pré-condição**             | Deve existir uma mensalidade pendente de pagamento.                                  |
| **Pós-condição**             | O pagamento é processado e seu status é registrado no sistema.                       |
| **Pontos de Inclusão**       | -                                                                                    |
| **Pontos de Extensão**       | -                                                                                    |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
| --- | --- |
| 1. Responsável seleciona uma mensalidade pendente. | |
| | 2. Sistema apresenta os dados do pagamento. |
| 3. Responsável informa os dados necessários para pagamento. | |
| | 4. Sistema envia a solicitação ao Gateway de Pagamento. |
| | 5. Gateway processa o pagamento. |
| | 6. Sistema registra o resultado do pagamento. |
| | 7. Sistema apresenta a confirmação do pagamento. |

### Fluxo Alternativo: Pagamento recusado

| Ações do Ator | Ações do Sistema |
| --- | --- |
| | 5.1. Gateway informa que o pagamento foi recusado. |
| | 5.2. Sistema registra o pagamento como pendente/recusado. |
| | 5.3. Sistema informa o responsável. |

---

# 🔹Especificação UC11

| Especificação de caso de uso |                                                                                                                                             |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| **Identificador**            | UC11                                                                                                                                        |
| **Nome**                     | Solicitar cancelamento de contrato                                                                                                          |
| **Atores**                   | Responsável, Motorista                                                                                                                      |
| **Sumário**                  | O responsável ou motorista deve poder solicitar o cancelamento de um contrato de transporte escolar, respeitando o aviso prévio de 30 dias. |
| **Pré-condição**             | Deve existir um contrato ativo entre as partes.                                                                                             |
| **Pós-condição**             | A solicitação de cancelamento é registrada e a data efetiva de encerramento é definida para 30 dias após a solicitação.                     |
| **Pontos de Inclusão**       | -                                                                                                                                           |
| **Pontos de Extensão**       | -                                                                                                                                           |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
| --- | --- |
| 1. Responsável ou motorista acessa o contrato. | |
| 2. Ator solicita o cancelamento. | |
| | 3. Sistema registra a solicitação e a data da solicitação. |
| | 4. Sistema calcula a data efetiva de encerramento para 30 dias à frente. |
| | 5. Sistema informa a data de encerramento às partes. |
| | 6. Sistema mantém o contrato ativo até a data de encerramento. |

### Fluxo Alternativo: Contrato já encerrado

| Ações do Ator | Ações do Sistema |
| --- | --- |
| 2. Ator solicita o cancelamento. | |
| | 2.1. Sistema identifica que o contrato não está ativo. |
| | 2.2. Sistema informa que não é possível solicitar o cancelamento. |

---

# 🔹Especificação UC12

| Especificação de caso de uso |                                                                                                                        |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| **Identificador**            | UC12                                                                                                                   |
| **Nome**                     | Cadastro de motorista                                                                                                  |
| **Atores**                   | Motorista                                                                                                              |
| **Sumário**                  | O sistema deve permitir que o motorista realize e mantenha seu cadastro com suas informações pessoais e profissionais. |
| **Pré-condição**             | O motorista deve estar autenticado para alterar um cadastro existente.                                                 |
| **Pós-condição**             | Os dados do motorista são registrados ou atualizados.                                                                  |
| **Pontos de Inclusão**       | -                                                                                                                      |
| **Pontos de Extensão**       | -                                                                                                                      |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
| --- | --- |
| 1. Motorista acessa o cadastro. | |
| | 2. Sistema apresenta o formulário com os dados necessários. |
| 3. Motorista informa ou altera seus dados. | |
| 4. Motorista confirma o cadastro. | |
| | 5. Sistema valida as informações. |
| | 6. Sistema registra ou atualiza o cadastro. |
| | 7. Sistema confirma a operação. |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
| --- | --- |
| | |

---

# 🔹Especificação UC13

| Especificação de caso de uso |                                                                                                                    |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| **Identificador**            | UC13                                                                                                               |
| **Nome**                     | Enviar documentos                                                                                                  |
| **Atores**                   | Motorista                                                                                                          |
| **Sumário**                  | O motorista deve poder enviar seus documentos para que sejam analisados e validados pelo administrador do sistema. |
| **Pré-condição**             | O motorista deve possuir cadastro.                                                                                 |
| **Pós-condição**             | Os documentos são armazenados e ficam disponíveis para validação.                                                  |
| **Pontos de Inclusão**       | -                                                                                                                  |
| **Pontos de Extensão**       | -                                                                                                                  |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
| --- | --- |
| 1. Motorista acessa a área de documentos. | |
| | 2. Sistema apresenta os documentos necessários. |
| 3. Motorista seleciona o tipo de documento. | |
| 4. Motorista envia o arquivo correspondente. | |
| | 5. Sistema valida o arquivo. |
| | 6. Sistema armazena o documento. |
| | 7. Sistema registra o documento como pendente de validação. |

### Fluxo Alternativo: Documento inválido

| Ações do Ator | Ações do Sistema |
| --- | --- |
| | 5.1. Sistema identifica arquivo inválido ou incompatível. |
| | 5.2. Sistema informa o motorista e solicita um novo arquivo. |
| | 5.3. Retorna ao passo 3. |

---

# 🔹Especificação UC14

| Especificação de caso de uso |                                                                                                                                         |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| **Identificador**            | UC14                                                                                                                                    |
| **Nome**                     | Gerenciar rota                                                                                                                          |
| **Atores**                   | Motorista, Serviço de Mapas                                                                                                             |
| **Sumário**                  | O motorista deve poder gerenciar sua rota de transporte escolar, utilizando o serviço de mapas para calcular a rota e o tempo estimado. |
| **Pré-condição**             | O motorista deve estar autenticado e possuir alunos/contratos ativos.                                                                   |
| **Pós-condição**             | A rota é registrada ou atualizada e o tempo estimado é disponibilizado.                                                                 |
| **Pontos de Inclusão**       | UC15 - Calcular rota otimizada                                                                                                          |
| **Pontos de Extensão**       | -                                                                                                                                       |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
| --- | --- |
| 1. Motorista acessa o gerenciamento de rotas. | |
| | 2. Sistema apresenta os alunos e endereços associados aos contratos. |
| 3. Motorista seleciona os alunos/paradas da rota. | |
| | 4. Sistema solicita o cálculo da rota otimizada. |
| | 5. Serviço de Mapas calcula a rota e o tempo estimado. |
| | 6. Sistema apresenta a rota calculada ao motorista. |
| 7. Motorista confirma a rota. | |
| | 8. Sistema salva a rota. |

### Fluxo Alternativo: Alteração de rota

| Ações do Ator | Ações do Sistema |
| --- | --- |
| 3. Motorista altera ou adiciona uma parada. | |
| | 3.1. Sistema recalcula a rota. |
| | 3.2. Sistema apresenta a nova rota e o tempo estimado. |

---

# 🔹Especificação UC15

| Especificação de caso de uso |                                                                                                                     |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| **Identificador**            | UC15                                                                                                                |
| **Nome**                     | Calcular rota otimizada                                                                                             |
| **Atores**                   | Motorista, Serviço de Mapas                                                                                         |
| **Sumário**                  | O sistema deve utilizar um serviço externo de mapas para calcular uma rota otimizada entre as paradas do motorista. |
| **Pré-condição**             | As paradas da rota devem estar cadastradas.                                                                         |
| **Pós-condição**             | A rota e o tempo estimado são retornados ao sistema.                                                                |
| **Pontos de Inclusão**       | -                                                                                                                   |
| **Pontos de Extensão**       | -                                                                                                                   |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
| --- | --- |
| | 1. Sistema recebe as paradas que devem fazer parte da rota. |
| | 2. Sistema envia as informações ao Serviço de Mapas. |
| | 3. Serviço de Mapas calcula a rota. |
| | 4. Serviço de Mapas retorna a rota e o tempo estimado. |
| | 5. Sistema apresenta o resultado. |

### Fluxo Alternativo: Serviço indisponível

| Ações do Ator | Ações do Sistema |
| --- | --- |
| | 3.1. Serviço de Mapas não está disponível. |
| | 3.2. Sistema informa que não foi possível calcular a rota. |
