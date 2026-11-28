### 3.3.2 Processo 2 – Divulgação e Captação de Clientes (TO-BE)

Este processo representa o fluxo proposto com a implantação da plataforma web institucional e complementar da Barbearia Seu Mustache. Participam do processo o **Cliente**, o **Site/Sistema (Plataforma Web)** e o **Aplicativo de Agendamento**. O fluxo inicia-se quando o cliente procura uma barbearia e acessa o site público para consultar serviços, preços, profissionais e localização. Caso deseje agendar, o sistema direciona o usuário para o aplicativo oficial e, após o atendimento, registra o cliente, sua origem de captação e sua pontuação no programa de fidelidade no banco de dados.

##### 3.3.2.1 Modelagem BPMN

![BPMN 2 - Divulgação e Captação TO-BE](../imagem/bpmn-2-divulgacao-to-be.png "Modelo BPMN do Processo 2 - TO-BE.")

##### 3.3.2.2 Detalhamento das atividades do usuário (user tasks)

#### Detalhamento das atividades

**Cliente acessa o site**

| **Campo** | **Tipo** | **Restrições** | **Valor default** |
| --- | --- | --- | --- |
| url_site | Link | Acesso via navegador desktop ou mobile | Página Inicial |

| **Comandos** | **Destino** | **Tipo** |
| --- | --- | --- |
| Ver serviços / Navegar | Consultar serviços e preços | default |
| Entrar / Cadastrar | Tela de autenticação e cadastro de cliente | - |

**Consultar serviços e preços**

| **Campo** | **Tipo** | **Restrições** | **Valor default** |
| --- | --- | --- | --- |
| catalogo_servicos | Tabela | Exibe nome, categoria, duração (min) e valor (R$) | - |
| barbeiros_disponiveis | Seleção única | Exibe especialidades dos profissionais da casa | - |
| localizacao_contato | Caixa de texto | Endereço, horário de funcionamento, WhatsApp e Instagram | - |

| **Comandos** | **Destino** | **Tipo** |
| --- | --- | --- |
| Baixar aplicativo / Agendar | Solicitar agendamento (Gateway = Sim) | default |
| Sair do site | Fim do processo (Gateway = Não) | cancel |

**Solicitar agendamento**

| **Campo** | **Tipo** | **Restrições** | **Valor default** |
| --- | --- | --- | --- |
| link_aplicativo | Link | Links diretos para Google Play (Android) e App Store (iOS) | - |
| origem_cliente | Seleção única | Instagram, Indicação, Google, Site, Passou em frente, Outro | - |

| **Comandos** | **Destino** | **Tipo** |
| --- | --- | --- |
| Ir para o aplicativo | Direcionar para o aplicativo | default |

**Cliente agenda (escolher serviço, barbeiro, data e horário)**

| **Campo** | **Tipo** | **Restrições** | **Valor default** |
| --- | --- | --- | --- |
| servico_escolhido | Seleção única | Obrigatório | - |
| profissional | Seleção única | Obrigatório | - |
| data_horario | Data e Hora | Obrigatório; somente horários livres | - |

| **Comandos** | **Destino** | **Tipo** |
| --- | --- | --- |
| Confirmar reserva | Atendimento | default |

##### 3.3.2.3 Wireframes (user tasks)

As interfaces correspondentes às atividades deste processo (Tela Inicial, Catálogo de Serviços, Nossos Barbeiros, Página do Aplicativo e Cadastro/Login do Cliente) estão detalhadas na seção [6. Interface do Sistema](../6-Interface-Sistema.md).
