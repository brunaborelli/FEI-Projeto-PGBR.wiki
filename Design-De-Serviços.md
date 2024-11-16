## Especificação dos Esquemas de Mensagens dos Serviços
![](https://github.com/brunaborelli/FEI-Projeto-PGBR/blob/main/images/DesignServiços/EsquemaAutenticacao.png)
![](https://github.com/brunaborelli/FEI-Projeto-PGBR/blob/main/images/DesignServiços/EsquemaEquipe.png)
![](https://github.com/brunaborelli/FEI-Projeto-PGBR/blob/main/images/DesignServiços/EsquemaFuncionario.png)
![](https://github.com/brunaborelli/FEI-Projeto-PGBR/blob/main/images/DesignServiços/EsquemaGerarRelatorio.jpg)
![](https://github.com/brunaborelli/FEI-Projeto-PGBR/blob/main/images/DesignServiços/EsquemaGerenciarProjeto1.png)![](https://github.com/brunaborelli/FEI-Projeto-PGBR/blob/main/images/DesignServiços/EsquemaGerenciarProjeto2.png)
![](https://github.com/brunaborelli/FEI-Projeto-PGBR/blob/main/images/DesignServiços/EsquemaNotificacao.png)
![](https://github.com/brunaborelli/FEI-Projeto-PGBR/blob/main/images/DesignServiços/EsquemaProjeto.png)
![](https://github.com/brunaborelli/FEI-Projeto-PGBR/blob/main/images/DesignServiços/EsquemaTarefas.png)

## Especificação das Interfaces de Serviço
![](https://github.com/brunaborelli/FEI-Projeto-PGBR/blob/main/images/DesignServiços/InterfaceAutenticacao.png)
![](https://github.com/brunaborelli/FEI-Projeto-PGBR/blob/main/images/DesignServiços/InterfaceEquipe.png)
![](https://github.com/brunaborelli/FEI-Projeto-PGBR/blob/main/images/DesignServiços/InterfaceFuncionario.png)
![](https://github.com/brunaborelli/FEI-Projeto-PGBR/blob/main/images/DesignServiços/InterfaceGerenciarProjeto.png)
![](https://github.com/brunaborelli/FEI-Projeto-PGBR/blob/main/images/DesignServiços/InterfaceNotificacao.png)
![](https://github.com/brunaborelli/FEI-Projeto-PGBR/blob/main/images/DesignServiços/InterfaceProjeto.png)
![](https://github.com/brunaborelli/FEI-Projeto-PGBR/blob/main/images/DesignServiços/InterfaceRelatorios.png)
![](https://github.com/brunaborelli/FEI-Projeto-PGBR/blob/main/images/DesignServiços/InterfaceTarefas.png)

## Especificação de Políticas e SLA’s das Operações dos Serviços
## Serviços de Autenticação

**Política:**
- Segurança com criptografia de dados.
- Registro dos logs de todas as tentativas de login.
- Bloqueio automático após 5 tentativas falhas de autenticação.

**SLA:**
- Disponibilidade: 99.9% para manter o serviço online.
- Tempo de resposta: inferior a 1 segundo por solicitação.
- Recuperação em caso de falha: 1 minuto.

---

## Serviço de Notificação

**Política:**
- Garantia de envio de e-mails com validação de integridade.
- Logs completos de notificações enviadas e suas respostas (erro ou sucesso).

**SLA:**
- Entrega de e-mails dentro de 2 minutos.
- Confirmação de entrega e exibição de mensagem em tempo real em menos de 500ms.
- Disponibilidade: 99.5%.

---

## Serviços de Equipes

**Política:**
- Controle de acesso para atribuição de membros.
- Logs de todas as alterações de equipe e visualizações.

**SLA:**
- Disponibilidade: 99.7%.
- Respostas a consultas e buscas de membros: menos de 1 segundo.
- Tempo de atualização de atribuições: 30 segundos.

---

## Serviço de Tarefas

**Política:**
- Registro de todas as modificações de tarefas e configurações.
- Segurança reforçada em operações de criação e salvamento.

**SLA:**
- Disponibilidade: 99.7%.
- Tempo de criação/salvamento: menos de 2 segundos.
- Atualizações em configurações e tarefas refletem em até 1 minuto.

---

## Serviços de Projetos

**Política:**
- Acesso controlado com permissões por níveis de usuário.
- Registro de todas as modificações de projetos.
- Segurança de dados com backups diários.

**SLA:**
- Disponibilidade: 99.8%.
- Resposta a consultas de projeto: em menos de 2 segundos.
- Atualizações refletidas em até 1 minuto após confirmação.

---

## Serviço de Gerar Relatórios

**Política:**
- Relatórios gerados com dados criptografados.
- Logs de geração e download de todos os relatórios.

**SLA:**
- Tempo de geração de relatórios: menos de 5 minutos.
- Disponibilidade: 99.5%.
- Download disponível por até 7 dias após geração.

---

## Serviço de Gerenciar Projeto

**Política:**
- Controle de acesso com base em permissões para visualização e atualização de projetos.
- Logs detalhados para auditorias de todas as modificações.

**SLA:**
- Disponibilidade: 99.8%.
- Tempo de resposta para obtenção de tipo e atualização: menos de 2 segundos.

---

## Serviços de Funcionário

**Política:**
- Acesso restrito a dados pessoais de funcionários.
- Registro de todas as operações envolvendo cadastro e busca de funcionários.

**SLA:**
- Disponibilidade: 99.7%.
- Tempo de resposta para consultas e registros: menos de 1 segundo.

## Diagrama de Realização de Serviços 
![](https://github.com/brunaborelli/FEI-Projeto-PGBR/blob/main/images/DesignServiços/DiagramaAutenticação.png)
![](https://github.com/brunaborelli/FEI-Projeto-PGBR/blob/main/images/DesignServiços/DiagramaEquipe.png)
![](https://github.com/brunaborelli/FEI-Projeto-PGBR/blob/main/images/DesignServiços/DiagramaFuncionario.png)
![](https://github.com/brunaborelli/FEI-Projeto-PGBR/blob/main/images/DesignServiços/DiagramaGerenciarProjeto.png)
![](https://github.com/brunaborelli/FEI-Projeto-PGBR/blob/main/images/DesignServiços/DiagramaNotificação.png)
![](https://github.com/brunaborelli/FEI-Projeto-PGBR/blob/main/images/DesignServiços/DiagramaTarefas.png)
![](https://github.com/brunaborelli/FEI-Projeto-PGBR/blob/main/images/DesignServiços/DiagramapROJETO.png)
![](https://github.com/brunaborelli/FEI-Projeto-PGBR/blob/main/images/DesignServiços/DiagramarRelatórios.png)