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