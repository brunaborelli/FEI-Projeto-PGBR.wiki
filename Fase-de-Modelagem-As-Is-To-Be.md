# **PGBR - Plataforma de Gestão Brasileira**

## **Modelo de Processo As Is**
![As_Is](https://github.com/brunaborelli/FEI-Projeto-PGBR/blob/main/images/logo/As_Is%20(1).png)

## Modelo de Processo To Be

### Login/Cadastro
![As_Is](https://github.com/brunaborelli/FEI-Projeto-PGBR/blob/main/images/logo/As_Is%20(1).png)

### Atribuir funcionários (equipe) ao projeto
![Atribuir Funcionario](https://github.com/brunaborelli/FEI-Projeto-PGBR/blob/main/images/logo/(To-Be)Atribuir-Funcionario.jpeg)

### Organizar Tarefa
![Organizar Tarefa](https://github.com/brunaborelli/FEI-Projeto-PGBR/blob/main/images/logo/(to-be)Organizar-Tarefa.png)

### Solcitiar Geração de Relatórios
![Solicitar Relatorio](https://github.com/brunaborelli/FEI-Projeto-PGBR/blob/main/images/logo/(To-be)Solicita-Relatorio.jpeg)

### Consultar Projeto
![Consultar Projeto](https://github.com/brunaborelli/FEI-Projeto-PGBR/blob/main/images/logo/to_be-consultar_projeto%20(1).png)

### Criar Projeto
![Criar Projeto](https://github.com/brunaborelli/FEI-Projeto-PGBR/blob/main/images/logo/to_be-Criar_Projeto.png)

### Atualizar Projeto
![Atualizar Projeto](https://github.com/brunaborelli/FEI-Projeto-PGBR/blob/main/images/logo/(To%20Be)%20-%20Atualizar_Projeto.png)

## Detalhamento das Tarefas

### Tabela: Acessar a plataforma
| **Nome da Tarefa**                    | Acessar a plataforma                     |
|---------------------------------------|------------------------------------------|
| **Dados de Entrada**                  | - Usuário <br> - Senha                   |
| **Detalhamento do passo a passo**     | - Login <br> &nbsp;&nbsp; - Inserir os dados <br> &nbsp;&nbsp; - Logar <br> - Cadastro <br> &nbsp;&nbsp; - Inserir os dados <br> &nbsp;&nbsp; - Verificar os dados <br> &nbsp;&nbsp; - Efetuar cadastro |
| **Dados de Saída**                    | Confirmação                              |

### Tabela: Solicita os dados para login
| **Nome da Tarefa**                    | Solicita os dados para login             |
|---------------------------------------|------------------------------------------|
| **Dados de Entrada**                  | - Usuário <br> - Senha                   |
| **Detalhamento do passo a passo**     |                                          |
| **Dados de Saída**                    | Confirmação                              |

### Tabela: Solicita os dados para cadastro
| **Nome da Tarefa**                    | Solicita os dados para cadastro          |
|---------------------------------------|------------------------------------------|
| **Dados de Entrada**                  | - Email <br> - Usuário <br> - Senha      |
| **Detalhamento do passo a passo**     | - Inserir os dados <br> - Enviar os dados |
| **Dados de Saída**                    | Confirmação                              |

### Tabela: Verifica os dados
| **Nome da Tarefa**                    | Verifica os dados                        |
|---------------------------------------|------------------------------------------|
| **Dados de Entrada**                  | - Email <br> - Usuário <br> - Senha      |
| **Detalhamento do passo a passo**     | - Receber os dados <br> - Conferir os dados |
| **Dados de Saída**                    | Confirmação                              |

### Tabela: Envia email para usuário
| **Nome da Tarefa**                    | Envia email para usuário                 |
|---------------------------------------|------------------------------------------|
| **Dados de Entrada**                  |                                          |
| **Detalhamento do passo a passo**     | - Enviar email para usuário <br> - Usuário confirma email |
| **Dados de Saída**                    | Confirmação                              |

### Tabela: Usuário Cadastrado
| **Nome da Tarefa**                    | Usuário Cadastrado                       |
|---------------------------------------|------------------------------------------|
| **Dados de Entrada**                  |                                          |
| **Detalhamento do passo a passo**     | - Confirmar que o usuário foi cadastrado |
| **Dados de Saída**                    | Confirmação                              |

### Tabela: Pesquisa funcionário
| **Nome da Tarefa**                    | Pesquisa funcionário                     |
|---------------------------------------|------------------------------------------|
| **Dados de Entrada**                  | - Nome ou matrícula do funcionário       |
| **Detalhamento do passo a passo**     | - Entrar no projeto previamente criado <br> - Buscar funcionário cadastrado |
| **Dados de Saída**                    | - Usuário                                |

### Tabela: Buscar funcionário na base de dados
| **Nome da Tarefa**                    | Buscar funcionário na base de dados      |
|---------------------------------------|------------------------------------------|
| **Dados de Entrada**                  | - Input da tarefa Pesquisa Funcionário   |
| **Detalhamento do passo a passo**     | - O sistema recebe o nome do usuário <br> - O sistema valida se o usuário existe na base de dados <br> - O sistema retorna informação de acordo com o resultado da validação |
| **Dados de Saída**                    | - Retorna ou não o usuário conforme a existência |

### Tabela: Exibir funcionários correspondentes
| **Nome da Tarefa**                    | Exibir funcionários correspondentes      |
|---------------------------------------|------------------------------------------|
| **Dados de Entrada**                  | - Usuário <br> - Resultado da validação  |
| **Detalhamento do passo a passo**     | - O sistema exibe o usuário validado, para que possa ser adicionado à equipe |
| **Dados de Saída**                    | - Usuário validado                       |

### Tabela: Não foram encontrados usuários correspondentes
| **Nome da Tarefa**                    | Não foram encontrados usuários correspondentes |
|---------------------------------------|------------------------------------------|
| **Dados de Entrada**                  | - Resultado da validação                 |
| **Detalhamento do passo a passo**     | - O sistema não retorna o usuário buscado <br> - O sistema exibe a informação de usuário não cadastrado <br> - O sistema possibilita uma nova busca |
| **Dados de Saída**                    | - Notificação de usuário não cadastrado  |

### Tabela: Registrar funcionário na equipe
| **Nome da Tarefa**                    | Registrar funcionário na equipe          |
|---------------------------------------|------------------------------------------|
| **Dados de Entrada**                  | - Usuário <br> - Resultado da validação  |
| **Detalhamento do passo a passo**     | - Gestor solicita adição de usuário à equipe <br> - Sistema atribui funcionário à equipe |
| **Dados de Saída**                    | - Confirmação                            |

### Tabela: Pesquisar Projeto
| **Nome da Tarefa**                    | Pesquisar Projeto                        |
|---------------------------------------|------------------------------------------|
| **Dados de Entrada**                  | - Nome do Projeto                        |
| **Detalhamento do passo a passo**     | - Inserir os dados <br> - Confirmar pesquisa |
| **Dados de Saída**                    | Confirmação                              |

### Tabela: Disponibilizar projeto para visualização
| **Nome da Tarefa**                    | Disponibilizar projeto para visualização |
|---------------------------------------|------------------------------------------|
| **Dados de Entrada**                  | - Nome do Projeto                        |
| **Detalhamento do passo a passo**     | - Pesquisar o nome do projeto no banco de dados <br> - Mostrar o projeto para o usuário |
| **Dados de Saída**                    | Confirmação                              |

### Tabela: Selecionar Modelo de Relatório (Gráfico ou Texto)
| **Nome da Tarefa**                    | Selecionar Modelo de Relatório           |
|---------------------------------------|------------------------------------------|
| **Dados de Entrada**                  | - Tipo de Relatório (Gráfico ou Texto)   |
| **Detalhamento do passo a passo**     | - Acessar o projeto <br> - Selecionar a opção de relatórios <br> - Escolher entre relatório Gráfico ou Texto <br> - Confirmar a escolha |
| **Dados de Saída**                    | Tipo de Relatório Selecionado (Gráfico ou Texto) |

### Tabela: Criar Projeto
| **Nome da Tarefa**                    | Criar Projeto                            |
|---------------------------------------|------------------------------------------|
| **Dados de Entrada**                  |                                          |
| **Detalhamento do passo a passo**     | - Solicitar criação de Projeto           |
| **Dados de Saída**                    | Confirmação                              |

### Tabela: Atualizar projeto no Banco de dados
| **Nome da Tarefa**                    | Atualizar projeto no Banco de dados      |
|---------------------------------------|------------------------------------------|
| **Dados de Entrada**                  | - Nome do Projeto <br> - Dados de Modificação |
| **Detalhamento do passo a passo**     | - Alterar os dados modificados no projeto <br> - Salvar as alterações no banco de dados |
| **Dados de Saída**                    | Confirmação                              |
