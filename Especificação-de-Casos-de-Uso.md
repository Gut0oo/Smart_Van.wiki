[Acesse Aqui](https://mackenzie365-my.sharepoint.com/:x:/r/personal/10436776_mackenzista_com_br/Documents/Anexos/Especificacao_caso%20de%20uso_smartvan.xlsx?d=wec7dd52ef4fe4c699eaef47696fb16b4&csf=1&web=1&e=hcqgdj)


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


