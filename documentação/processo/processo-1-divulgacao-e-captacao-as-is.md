### 3.3.1 Processo 1 – Divulgação e Captação de Clientes (AS-IS)

Este processo representa a situação atual de divulgação e captação de clientes da Barbearia Seu Mustache, realizada de forma informal pelas redes sociais e pelo aplicativo externo de agendamento. Participam do fluxo o **Barbeiro** e o **Cliente**. O processo inicia-se quando o barbeiro realiza uma divulgação simples (no Instagram ou boca a boca) e encerra-se após a decisão e o eventual registro do agendamento no aplicativo externo, sem qualquer coleta estruturada de dados de origem ou fidelização.

##### 3.3.1.1 Modelagem BPMN

![BPMN 1 - Divulgação e Captação AS-IS](../imagem/bpmn-1-divulgacao-as-is.png "Modelo BPMN do Processo 1 - AS-IS.")

##### 3.3.1.2 Detalhamento das atividades do usuário (user tasks)

#### Detalhamento das atividades

**Realizar divulgação no Instagram / Boca a boca**

| **Campo** | **Tipo** | **Restrições** | **Valor default** |
| --- | --- | --- | --- |
| descricao_postagem | Área de texto | Publicação esporádica no Instagram sem calendário editorial | - |
| midia_divulgacao | Imagem | Imagem simples ou gerada por IA | - |

| **Comandos** | **Destino** | **Tipo** |
| --- | --- | --- |
| Publicar / Divulgar | Conhece a barbearia e demonstra interesse | default |

**Conhece a barbearia e demonstra interesse**

| **Campo** | **Tipo** | **Restrições** | **Valor default** |
| --- | --- | --- | --- |
| canal_contato | Seleção única | Instagram ou indicação boca a boca | - |

| **Comandos** | **Destino** | **Tipo** |
| --- | --- | --- |
| Acessar link / aplicativo | Acessar aplicativo para agendamento | default |

**Acessar aplicativo para agendamento**

| **Campo** | **Tipo** | **Restrições** | **Valor default** |
| --- | --- | --- | --- |
| acesso_app | Link | Redirecionamento manual para o app externo de reservas | - |

| **Comandos** | **Destino** | **Tipo** |
| --- | --- | --- |
| Abrir aplicativo | Selecionar serviço, barbeiro, data e horário | default |

**Selecionar serviço, barbeiro, data e horário**

| **Campo** | **Tipo** | **Restrições** | **Valor default** |
| --- | --- | --- | --- |
| servico | Seleção única | Obrigatório; lista de serviços do app externo | - |
| barbeiro | Seleção única | Obrigatório; profissional disponível | - |
| data_hora | Data e Hora | Obrigatório; conforme disponibilidade na agenda | - |

| **Comandos** | **Destino** | **Tipo** |
| --- | --- | --- |
| Confirmar agendamento | Confirmar e registrar agendamento (Gateway = Sim) | default |
| Cancelar / Desistir | Encerrar agendamento (Gateway = Não) | cancel |

**Encerrar agendamento**

| **Campo** | **Tipo** | **Restrições** | **Valor default** |
| --- | --- | --- | --- |
| motivo_desistencia | Caixa de texto | Não registrado pelo estabelecimento atualmente | - |

| **Comandos** | **Destino** | **Tipo** |
| --- | --- | --- |
| Fechar aplicativo | Processo Encerrado | cancel |

##### 3.3.1.3 Wireframes (user tasks)

*Processo atual (AS-IS) executado externamente via Instagram e aplicativo de terceiros, sem telas próprias da plataforma web.*
