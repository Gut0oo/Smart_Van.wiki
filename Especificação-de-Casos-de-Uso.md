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



---

# 🔹Especificação UC05
