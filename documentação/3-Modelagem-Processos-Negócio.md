## 3. Modelagem dos Processos de Negócio

> **Links Úteis**:
> - [Modelagem de Processos AS-IS x TO-BE](https://dheka.com.br/modelagem-as-is-to-be/)
> - [20 Dicas Práticas de Modelagem de Processos](https://dheka.com.br/20-dicas-praticas-de-modelagem-de-processos/)

### 3.1. Modelagem da situação atual (Modelagem AS IS)

A Barbearia Seu Mustache, localizada no Barreiro (Belo Horizonte/MG), opera atualmente com dois barbeiros e sem funcionários administrativos. Embora o estabelecimento já utilize um aplicativo externo para o agendamento de horários, as demais rotinas operacionais e gerenciais ocorrem de maneira manual, fragmentada e sem integração de dados.

A partir do levantamento realizado com o responsável pelo negócio, foram mapeados dois processos principais que concentram os maiores gargalos:

1. **Divulgação e Captação de Clientes (AS-IS):** A atração de novos clientes depende exclusivamente de publicações esporádicas no Instagram (muitas vezes feitas sem estratégia de conteúdo definida) e do boca a boca. Quando um cliente conhece a barbearia e demonstra interesse, ele precisa acessar diretamente o aplicativo externo para consultar horários e agendar o serviço. Esse fluxo não possui nenhuma etapa de registro sistemático que permita identificar como o cliente conheceu o estabelecimento ou medir o retorno das divulgações. Além disso, em casos de faltas ou cancelamentos de última hora, a tentativa manual de preencher o horário vago frequentemente falha, gerando ociosidade.
2. **Controle Financeiro (AS-IS):** O acompanhamento das receitas e despesas é feito de forma informal, combinando anotações manuais em caderno e controles mantidos "de cabeça" pelo responsável. Após o atendimento e o pagamento do cliente, o barbeiro anota o valor recebido e registra manualmente as despesas operacionais (como aluguel, energia e internet). A ausência de um sistema centralizado exige esforço manual para consolidar os números ao final do mês, dificulta o cálculo preciso do lucro líquido e impede a visualização rápida de indicadores como ticket médio, faturamento por profissional ou serviços mais rentáveis.


#### Diagrama BPMN 1 — Divulgação e Captação de Clientes (AS-IS)
![BPMN 1 - Divulgação e Captação AS-IS](imagem/bpmn-1-divulgacao-as-is.png)

#### Diagrama BPMN 3 — Controle Financeiro (AS-IS)
![BPMN 3 - Controle Financeiro AS-IS](imagem/bpmn-3-financeiro-as-is.png.png)
---

### 3.2. Descrição geral da proposta (Modelagem TO BE)

Para eliminar os gargalos identificados sem gerar retrabalho na operação diária, a proposta consiste no desenvolvimento de uma **plataforma web complementar** ao aplicativo de agendamento já utilizado pela barbearia. A solução divide-se em uma **área pública/do cliente** (focada em vitrine digital, captação e fidelização) e um **painel administrativo** (focado em gestão financeira e operacional).

#### Alinhamento estratégico e oportunidades de melhoria
* **Presença Digital e Captação Estruturada (Processo 1):** Criação de um site institucional moderno contendo a história da barbearia, especialidades dos barbeiros, catálogo atualizado de serviços com preços e duração, localização e canais de contato. Ao clicar para agendar, o cliente é direcionado para o aplicativo oficial, mantendo a praticidade já consolidada. Ao criar conta na plataforma web, o sistema registra a origem do cliente (*Instagram, Indicação, Google, Passou em frente*, etc.) e vincula seu histórico a um programa de fidelidade.
* **Centralização e Inteligência Financeira (Processo 2):** Substituição das anotações em caderno por um módulo integrado de *Caixa e Vendas* e *Financeiro* no painel administrativo. Cada atendimento concluído registra cliente, serviço, barbeiro (com cálculo de comissão), valor e forma de pagamento, alimentando automaticamente o fluxo de caixa, o controle de contas a pagar e um dashboard em tempo real com indicadores de desempenho.

#### Limites da solução
* **Não substituição do app de agendamento:** A plataforma web não tem como objetivo substituir o aplicativo atual de reservas, atuando como uma camada complementar de divulgação, relacionamento e retaguarda administrativa.
* **Dependência de alimentação inicial e operacional:** A precisão dos indicadores financeiros e dos relatórios depende do registro contínuo dos atendimentos concluídos e das despesas fixas/variáveis por parte dos barbeiros/administrador no painel.
* **Disponibilidade de recursos:** Funcionalidades como integração com mapas interativos e links diretos para lojas de aplicativos dependem da configuração final dos dados comerciais pelo estabelecimento.

#### Diagrama BPMN 2 — Divulgação e Captação de Clientes (TO-BE)
![BPMN 2 - Divulgação e Captação TO-BE](imagem/bpmn-2-divulgacao-to-be.png)

#### Diagrama BPMN 4 — Controle Financeiro (TO-BE)
![BPMN 4 - Controle Financeiro TO-BE](imagem/bpmn-4-financeiro-to-be.png.png)
---

### 3.3. Modelagem dos processos

Como o escopo do projeto abrange o mapeamento comparativo (situação atual vs. situação proposta) de dois macroprocessos da barbearia, a estrutura de detalhamento está organizada nos quatro modelos abaixo:

[PROCESSO 1 - Divulgação e Captação de Clientes (AS-IS)](./processos/processo-1-divulgacao-e-captacao-as-is.md "Detalhamento do Processo 1 - AS-IS.")

[PROCESSO 2 - Divulgação e Captação de Clientes (TO-BE)](./processos/processo-2-divulgacao-e-captacao-to-be.md "Detalhamento do Processo 2 - TO-BE.")

[PROCESSO 3 - Controle Financeiro (AS-IS)](./processos/processo-3-controle-financeiro-as-is.md "Detalhamento do Processo 3 - AS-IS.")

[PROCESSO 4 - Controle Financeiro (TO-BE)](./processos/processo-4-controle-financeiro-to-be.md "Detalhamento do Processo 4 - TO-BE.")
