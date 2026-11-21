[Acesse Aqui](https://mackenzie365-my.sharepoint.com/:x:/g/personal/10436776_mackenzista_com_br/IQAu1X3s_vRpTJ6u9HaW-xa0AXGRZVAzVpAp9673YIUgpBc?email=gustavomelo.silva%40mackenzista.com.br&e=H1dQhZ)


> **Legenda:** ⚪ não implementado nesta versão · 🟡 implementado em parte · sem marcação: implementado.

# 🔹Especificação UC02

| Campo | Descrição |
|---|---|
| **Identificador** | UC02 |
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

# 🔹Especificação UC03

> ⚪ **Não implementado nesta versão do projeto.** O caso faz parte do escopo, mas a alteração dos dados cadastrais não foi desenvolvida.

| Especificação de caso de uso                |                                                                             |
| ------------------------------------------- | --------------------------------------------------------------------------- |
| Identificador                               | UC03                                                                        |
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

# 🔹Especificação UC04

> 🟡 **Implementado em parte:** o cadastro do responsável foi implementado; a alteração dos dados depois do cadastro não.

| Especificação de caso de uso |                                                                                                            |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------- |
| **Identificador**            | UC04                                                                                                       |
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

# 🔹Especificação UC05

> 🟡 **Implementado em parte:** o cadastro do filho (com escola e endereço) foi implementado; a alteração dos dados depois do cadastro não.

| Especificação de caso de uso |                                                                                                                                    |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| **Identificador**            | UC05                                                                                                                               |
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

# 🔹Especificação UC06

| Especificação de caso de uso |                                                                                                                                                                  |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Identificador**            | UC06                                                                                                                                                             |
| **Nome**                     | Buscar motorista                                                                                                                                                 |
| **Atores**                   | Responsável                                                                                                                                                      |
| **Sumário**                  | O responsável pesquisa motoristas validados que atendem a escola do aluno, filtrando por escola, horário da aula, cidade ou nome do motorista.                   |
| **Pré-condição**             | O responsável deve estar autenticado e ter pelo menos um aluno cadastrado.                                                                                       |
| **Pós-condição**             | O sistema apresenta os motoristas e os horários compatíveis com os filtros, com o preço e as vagas de cada horário.                                              |
| **Pontos de Inclusão**       | -                                                                                                                                                                |
| **Pontos de Extensão**       | -                                                                                                                                                                |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
| --- | --- |
| 1. Responsável acessa a busca de motoristas. | |
| | 2. Sistema apresenta os filtros: escola, horário da aula, cidade e nome do motorista. |
| 3. Responsável escolhe a escola e, se quiser, o horário da aula e a cidade. | |
| 4. Responsável solicita a pesquisa. | |
| | 5. Sistema pesquisa os motoristas com cadastro validado que atendem a escola, considerando os horários de aula até 30 minutos antes ou depois do informado. |
| | 6. Sistema apresenta os motoristas e os horários com vaga, mostrando o preço do motorista e as vagas restantes de cada horário. |
| 7. Responsável seleciona um motorista para consultar seus dados. | |
| | 8. Sistema apresenta o perfil do motorista: veículo, total de famílias já atendidas e os horários com preço e lotação. |

### Fluxo Alternativo: Busca pelo nome do motorista

| Ações do Ator | Ações do Sistema |
| --- | --- |
| 3. Responsável informa apenas o nome do motorista. | |
| | 5.1. Sistema pesquisa o motorista pelo nome em todas as escolas. |
| | 5.2. Sistema apresenta os horários do motorista; os lotados aparecem com 0 vagas. |

### Fluxo Alternativo: Nenhum motorista encontrado

| Ações do Ator | Ações do Sistema |
| --- | --- |
| | 5.1. Sistema não encontra motoristas compatíveis com os filtros. |
| | 5.2. Sistema informa que nenhum motorista foi encontrado. |

### Fluxo Alternativo: Responsável sem aluno cadastrado

| Ações do Ator | Ações do Sistema |
| --- | --- |
| | 5.1. Sistema identifica que o responsável não tem aluno cadastrado. |
| | 5.2. Sistema solicita o cadastro de um aluno antes da busca. |

---

# 🔹Especificação UC07

| Especificação de caso de uso |                                                                                                                                       |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| **Identificador**            | UC07                                                                                                                                  |
| **Nome**                     | Contratar motorista                                                                                                                   |
| **Atores**                   | Responsável, Motorista                                                                                                                |
| **Sumário**                  | O responsável envia uma proposta de contratação para um horário do motorista, e o motorista aceita ou recusa a proposta.              |
| **Pré-condição**             | O responsável deve ter um aluno cadastrado; o motorista deve estar validado e atender a escola do aluno nesse horário.               |
| **Pós-condição**             | O contrato fica ativo e a primeira mensalidade é gerada, ou a proposta fica registrada como recusada.                                |
| **Pontos de Inclusão**       | UC08 - Negociar proposta                                                                                                              |
| **Pontos de Extensão**       | -                                                                                                                                     |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
| --- | --- |
| 1. Responsável abre o perfil do motorista e escolhe um horário. | |
| 2. Responsável escolhe o aluno. | |
| | 3. Sistema preenche o valor da mensalidade com o preço do motorista para o horário (UC08). |
| 4. Responsável envia a proposta. | |
| | 5. Sistema confere se o aluno pertence ao responsável, se estuda na escola do horário, se há vaga e se não existe outra proposta pendente igual. |
| | 6. Sistema registra a proposta como "aguardando motorista" e notifica o motorista. |
| 7. Motorista abre a proposta, com o aluno, o endereço do aluno, a escola, o horário, o valor proposto e o seu preço. | |
| 8. Motorista aceita a proposta. | |
| | 9. Sistema confere de novo se há vaga e se o aluno ainda não tem contrato ativo. |
| | 10. Sistema ativa o contrato, gera a primeira mensalidade (vence no dia da assinatura) e notifica o responsável. |

### Fluxo Alternativo: Motorista recusa

| Ações do Ator | Ações do Sistema |
| --- | --- |
| 8. Motorista recusa a proposta. | |
| | 8.1. Sistema registra a recusa. |
| | 8.2. Sistema notifica o responsável de que a proposta foi recusada. |

### Fluxo Alternativo: Horário sem vagas

| Ações do Ator | Ações do Sistema |
| --- | --- |
| | 5.1 ou 9.1. Sistema identifica que o horário não tem mais vagas. |
| | 5.2 ou 9.2. Sistema informa que o horário está sem vagas e não registra a proposta ou o aceite. |

### Fluxo Alternativo: Aluno de outra escola

| Ações do Ator | Ações do Sistema |
| --- | --- |
| | 5.1. Sistema identifica que o aluno não estuda na escola do horário escolhido. |
| | 5.2. Sistema informa que o aluno é de outra escola. |

### Fluxo Alternativo: Aluno em aviso prévio com outro motorista

| Ações do Ator | Ações do Sistema |
| --- | --- |
| | 10.1. Sistema identifica que o aluno tem um contrato em aviso prévio. |
| | 10.2. Sistema ativa o novo contrato com início na data de encerramento do anterior; até lá, o aluno não entra nas rotas nem nas cobranças do novo motorista. |

---

# 🔹Especificação UC08

| Especificação de caso de uso |                                                                                                                                           |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| **Identificador**            | UC08                                                                                                                                      |
| **Nome**                     | Negociar proposta                                                                                                                         |
| **Atores**                   | Responsável, Motorista                                                                                                                    |
| **Sumário**                  | O responsável define o valor da mensalidade da proposta: o preço que o motorista definiu para o horário ou outro valor proposto por ele. |
| **Pré-condição**             | Deve existir uma solicitação de contratação para um horário do motorista.                                                                |
| **Pós-condição**             | A proposta é registrada com o valor escolhido e fica aguardando a decisão do motorista.                                                 |
| **Pontos de Inclusão**       | -                                                                                                                                         |
| **Pontos de Extensão**       | -                                                                                                                                         |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
| --- | --- |
| | 1. Sistema apresenta o preço definido pelo motorista para o horário. |
| 2. Responsável mantém o preço ou informa outro valor, maior que zero. | |
| | 3. Sistema avisa se o valor está abaixo, igual ou acima do preço do motorista. |
| 4. Responsável envia a proposta. | |
| | 5. Sistema registra a proposta com o valor escolhido e notifica o motorista. |
| 6. Motorista analisa a diferença entre o valor proposto e o seu preço e aceita ou recusa (UC07). | |

### Fluxo Alternativo: Horário sem preço definido

| Ações do Ator | Ações do Sistema |
| --- | --- |
| | 1.1. Sistema identifica que o horário não tem preço definido. |
| | 1.2. Sistema exige que o responsável informe o valor da proposta. |

> Não há contraproposta: o motorista aceita ou recusa. Depois de uma recusa, o responsável pode enviar uma nova proposta com outro valor.

---

# 🔹Especificação UC09

| Especificação de caso de uso |                                                                                                                                                 |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| **Identificador**            | UC09                                                                                                                                            |
| **Nome**                     | Registrar falta                                                                                                                                 |
| **Atores**                   | Responsável                                                                                                                                     |
| **Sumário**                  | O responsável registra que o aluno vai faltar em determinado dia, avisando o motorista de que o transporte não será necessário.               |
| **Pré-condição**             | O responsável deve estar autenticado e o aluno deve ter contrato ativo.                                                                        |
| **Pós-condição**             | A falta é registrada, o motorista é avisado e o aluno fica fora da rota desse dia quando ela for gerada.                                      |
| **Pontos de Inclusão**       | -                                                                                                                                               |
| **Pontos de Extensão**       | -                                                                                                                                               |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
| --- | --- |
| 1. Responsável abre os dados do aluno. | |
| | 2. Sistema apresenta as próximas faltas registradas. |
| 3. Responsável informa a data da falta (hoje ou futura) e, se quiser, o motivo. | |
| 4. Responsável confirma o registro. | |
| | 5. Sistema registra a falta. |
| | 6. Sistema avisa na hora o motorista que levaria o aluno nesse dia. |
| | 7. Na próxima geração da rota desse dia, o sistema deixa o aluno de fora. |

### Fluxo Alternativo: Data inválida ou falta repetida

| Ações do Ator | Ações do Sistema |
| --- | --- |
| | 5.1. Sistema identifica que a data já passou ou que a falta já foi registrada. |
| | 5.2. Sistema informa o motivo e não registra a falta. |

### Fluxo Alternativo: Remover falta

| Ações do Ator | Ações do Sistema |
| --- | --- |
| 1. Responsável remove uma falta registrada. | |
| | 1.1. Sistema apaga a falta, e o aluno volta a entrar na rota desse dia quando ela for gerada. |

---

# 🔹Especificação UC10

| Especificação de caso de uso |                                                                                                               |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------- |
| **Identificador**            | UC10                                                                                                          |
| **Nome**                     | Consultar mensalidade                                                                                         |
| **Atores**                   | Responsável                                                                                                   |
| **Sumário**                  | O responsável consulta os valores e a situação das mensalidades referentes ao serviço contratado.            |
| **Pré-condição**             | O responsável deve estar autenticado e possuir contrato.                                                      |
| **Pós-condição**             | As informações das mensalidades são apresentadas ao responsável.                                              |
| **Pontos de Inclusão**       | -                                                                                                             |
| **Pontos de Extensão**       | -                                                                                                             |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
| --- | --- |
| 1. Responsável acessa a tela inicial ou um contrato. | |
| | 2. Sistema apresenta as mensalidades em aberto (na tela inicial) ou todas as mensalidades do contrato. |
| 3. Responsável consulta uma mensalidade. | |
| | 4. Sistema apresenta valor, competência, vencimento e situação: pendente, paga (com a data do pagamento) ou atrasada. |

### Fluxo Alternativo: Nenhuma mensalidade

| Ações do Ator | Ações do Sistema |
| --- | --- |
| | 2.1. Sistema identifica que não há mensalidades em aberto. |
| | 2.2. Sistema informa que não há mensalidades em aberto. |

---

# 🔹Especificação UC11

| Especificação de caso de uso |                                                                                                                                                       |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Identificador**            | UC11                                                                                                                                                  |
| **Nome**                     | Solicitar cancelamento de contrato                                                                                                                    |
| **Atores**                   | Responsável, Motorista                                                                                                                                |
| **Sumário**                  | O responsável ou o motorista solicita o cancelamento de um contrato de transporte escolar, que segue ativo até o próximo vencimento da mensalidade. |
| **Pré-condição**             | Deve existir um contrato ativo entre as partes.                                                                                                       |
| **Pós-condição**             | A solicitação é registrada e a data efetiva de encerramento é definida como o próximo vencimento da mensalidade.                                    |
| **Pontos de Inclusão**       | -                                                                                                                                                     |
| **Pontos de Extensão**       | -                                                                                                                                                     |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
| --- | --- |
| 1. Responsável ou motorista acessa o contrato. | |
| 2. Ator solicita o cancelamento e informa o motivo. | |
| | 3. Sistema registra a solicitação, a data da solicitação e quem pediu. |
| | 4. Sistema define a data de encerramento como o próximo vencimento da mensalidade. |
| | 5. Sistema informa a data de encerramento à outra parte. |
| | 6. Sistema mantém o contrato ativo até a data de encerramento, com rotas e mensalidades normais; nesse dia, nenhuma mensalidade nova é gerada. |
| | 7. Na data de encerramento, o sistema encerra o contrato e avisa as duas partes, apontando se há mensalidades pendentes. |

### Fluxo Alternativo: Contrato não ativo

| Ações do Ator | Ações do Sistema |
| --- | --- |
| 2. Ator solicita o cancelamento. | |
| | 2.1. Sistema identifica que o contrato não está ativo. |
| | 2.2. Sistema informa que não é possível solicitar o cancelamento. |

### Fluxo Alternativo: Cancelamento já solicitado

| Ações do Ator | Ações do Sistema |
| --- | --- |
| 2. Ator solicita o cancelamento. | |
| | 2.1. Sistema identifica que já existe uma solicitação para o contrato. |
| | 2.2. Sistema informa que o cancelamento já foi solicitado e mantém a primeira solicitação. |

---

# 🔹Especificação UC12

> 🟡 **Implementado em parte:** o cadastro do motorista, do veículo, do endereço de partida e dos horários com preço foi implementado; a alteração dos dados pessoais depois do cadastro não.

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

> ⚪ **Não implementado nesta versão do projeto.** O envio de documentos não foi desenvolvido: o administrador valida o cadastro do motorista sem documentos anexados.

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

# 🔹Especificação UC15

| Especificação de caso de uso |                                                                                                                                                         |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Identificador**            | UC15                                                                                                                                                    |
| **Nome**                     | Gerenciar rota                                                                                                                                          |
| **Atores**                   | Motorista, Serviço de Mapas                                                                                                                             |
| **Sumário**                  | O motorista gera a rota de ida ou de volta de um dia para um dos seus horários, com o serviço de mapas, e navega por ela no Google Maps.               |
| **Pré-condição**             | O motorista deve estar autenticado e ter endereço de partida, veículo e contratos ativos no horário escolhido.                                        |
| **Pós-condição**             | A rota é registrada com as paradas na ordem e os horários previstos, e os responsáveis são avisados do horário previsto de cada aluno.              |
| **Pontos de Inclusão**       | UC16 - Calcular rota otimizada                                                                                                                          |
| **Pontos de Extensão**       | -                                                                                                                                                       |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
| --- | --- |
| 1. Motorista acessa a rota do dia. | |
| 2. Motorista escolhe o dia, o horário (escola e início da aula), o trajeto (ida ou volta) e, se quiser, o horário de saída. | |
| 3. Motorista solicita a rota. | |
| | 4. Sistema reúne os alunos com contrato ativo no horário, sem os que têm falta no dia e sem os contratos encerrados ou que ainda não começaram. |
| | 5. Sistema calcula o percurso (UC16): na ida, da partida do motorista até a escola passando pelas casas; na volta, da escola até a partida passando pelas casas. |
| | 6. Sistema registra a rota com as paradas, os horários previstos, a distância e o tempo estimado. |
| | 7. Sistema avisa cada responsável do horário previsto do seu aluno. |
| 8. Motorista abre a rota no Google Maps, saindo do seu endereço de partida. | |

### Fluxo Alternativo: Alteração na rota

| Ações do Ator | Ações do Sistema |
| --- | --- |
| 3. Motorista gera a rota de novo depois de uma falta, de um aluno novo ou com outro horário de saída ou veículo. | |
| | 3.1. Sistema refaz a rota com os alunos atuais. |
| | 3.2. Se nada mudou, o sistema devolve a rota já gerada, sem avisar os responsáveis de novo. |

### Fluxo Alternativo: Chegada depois do limite

| Ações do Ator | Ações do Sistema |
| --- | --- |
| | 6.1. Sistema identifica que, na ida, a chegada à escola passa do limite (15 minutos antes do início da aula). |
| | 6.2. Sistema gera a rota mesmo assim e avisa o motorista de quantos minutos precisa adiantar a saída. |

### Fluxo Alternativo: Rota sem alunos

| Ações do Ator | Ações do Sistema |
| --- | --- |
| | 4.1. Sistema identifica que não há alunos para o horário nesse dia. |
| | 4.2. Sistema informa que não há alunos para a rota. |

---

# 🔹Especificação UC16

| Especificação de caso de uso |                                                                                                                                       |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| **Identificador**            | UC16                                                                                                                                  |
| **Nome**                     | Calcular rota otimizada                                                                                                               |
| **Atores**                   | Motorista, Serviço de Mapas                                                                                                           |
| **Sumário**                  | O sistema usa o Google Maps para localizar os endereços e calcular a ordem das paradas, a distância e o tempo estimado da rota.     |
| **Pré-condição**             | A partida, as casas dos alunos e a escola devem ter endereço cadastrado.                                                             |
| **Pós-condição**             | A rota é calculada, com a ordem das paradas, a distância, o tempo estimado e o horário previsto em cada parada.                    |
| **Pontos de Inclusão**       | -                                                                                                                                     |
| **Pontos de Extensão**       | -                                                                                                                                     |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
| --- | --- |
| | 1. Sistema recebe a partida, as casas dos alunos, o destino e o horário de saída. |
| | 2. Sistema obtém as coordenadas dos endereços que ainda não têm (Geocoding API). |
| | 3. Sistema envia as paradas ao Google Maps (Routes API). |
| | 4. Google Maps devolve a melhor ordem das paradas, a distância e o tempo, considerando o trânsito no horário de saída. |
| | 5. Sistema calcula o horário previsto em cada parada. |

### Fluxo Alternativo: Endereço não localizado

| Ações do Ator | Ações do Sistema |
| --- | --- |
| | 2.1. Sistema não consegue as coordenadas de um endereço. |
| | 2.2. Sistema informa que um endereço da rota está sem coordenadas e não gera a rota. |

---

# 🔹Especificação UC20

| Especificação de caso de uso |                                                                                                                                                   |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Identificador**            | UC20                                                                                                                                              |
| **Nome**                     | Registrar pagamento de mensalidade                                                                                                                |
| **Atores**                   | Motorista                                                                                                                                         |
| **Sumário**                  | O sistema não processa pagamentos: o responsável paga o motorista diretamente, e o motorista registra no sistema que recebeu a mensalidade.     |
| **Pré-condição**             | Deve existir uma mensalidade pendente ou atrasada de um contrato do motorista.                                                                   |
| **Pós-condição**             | A mensalidade fica paga, com a data do pagamento, o registro fica na auditoria e o responsável é notificado.                                    |
| **Pontos de Inclusão**       | -                                                                                                                                                 |
| **Pontos de Extensão**       | -                                                                                                                                                 |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
| --- | --- |
| 1. Motorista acessa as cobranças ou um contrato. | |
| | 2. Sistema apresenta as mensalidades (em aberto, pagas ou todas) e o total a receber. |
| 3. Motorista seleciona uma mensalidade e registra o pagamento. | |
| 4. Motorista confirma. | |
| | 5. Sistema marca a mensalidade como paga, com a data de hoje, e registra a ação na auditoria. |
| | 6. Sistema notifica o responsável. |

### Fluxo Alternativo: Mensalidade já paga

| Ações do Ator | Ações do Sistema |
| --- | --- |
| | 5.1. Sistema identifica que a mensalidade já está paga. |
| | 5.2. Sistema informa que a mensalidade já consta como paga. |

> **Geração automática:** no dia do vencimento, o sistema gera a mensalidade de cada contrato ativo e avisa o responsável. A primeira vence no dia da assinatura, e as seguintes no mesmo dia dos meses seguintes (em mês mais curto, no último dia). Mensalidade vencida sem pagamento passa para "atrasada", e o responsável é avisado.
