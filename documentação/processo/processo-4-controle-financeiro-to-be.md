### 3.3.4 Processo 4 – Controle Financeiro (TO-BE)

Este processo representa o fluxo futuro do controle financeiro integrado ao painel administrativo da plataforma web da Barbearia Seu Mustache. Participam do processo o **Cliente**, o **Sistema** e o **Financeiro (Administrador/Barbeiro)**. O fluxo inicia-se com a conclusão do atendimento e pagamento do cliente, seguindo para o registro estruturado do atendimento e das despesas no painel, persistência em banco de dados, atualização automática de receitas e despesas e geração de indicadores em tempo real no dashboard e nos relatórios gerenciais.

##### 3.3.4.1 Modelagem BPMN

![BPMN 4 - Controle Financeiro TO-BE](../imagem/bpmn-4-financeiro-to-be.png.png "Modelo BPMN do Processo 4 - TO-BE.")

##### 3.3.4.2 Detalhamento das atividades do usuário (user tasks)

#### Detalhamento das atividades

**Realiza atendimento concluído e Efetua pagamento**

| **Campo** | **Tipo** | **Restrições** | **Valor default** |
| --- | --- | --- | --- |
| cliente | Seleção única | Obrigatório; cliente cadastrado ou avulso | - |
| servico | Seleção única | Obrigatório; vinculado ao catálogo de serviços | - |
| barbeiro | Seleção única | Obrigatório; vinculado ao percentual de comissão | - |
| forma_pagamento | Seleção única | Obrigatório (Pix, Cartão, Dinheiro) | - |
| status_pagamento | Seleção única | Pago, Pendente ou Cancelado | Pago |

| **Comandos** | **Destino** | **Tipo** |
| --- | --- | --- |
| Registrar venda | Sistema registra cliente, origem e fidelidade | default |

**Registra dados do atendimento e cadastra despesas**

| **Campo** | **Tipo** | **Restrições** | **Valor default** |
| --- | --- | --- | --- |
| tipo_movimentacao | Seleção única | Entrada ou Saída (Despesa) | - |
| categoria_financeira | Seleção única | Obrigatório (ex.: Atendimentos, Aluguel, Energia, Internet) | - |
| descricao | Caixa de texto | Obrigatório; mínimo de 3 caracteres | - |
| valor | Número | Obrigatório; formato monetário (R$ > 0) | - |
| data_vencimento_pagamento | Data | Obrigatório (dd-mm-aaaa) | Data atual |

| **Comandos** | **Destino** | **Tipo** |
| --- | --- | --- |
| Salvar movimentação | Atualiza receitas e despesas | default |
| Cancelar | Volta para listagem financeira | cancel |

**Visualiza receitas e despesas / Dashboard e Relatórios**

| **Campo** | **Tipo** | **Restrições** | **Valor default** |
| --- | --- | --- | --- |
| filtro_periodo | Seleção única | Últimos 7 dias, Mensal ou Período personalizado | Últimos 7 dias |
| indicadores_gerenciais | Tabela | Faturamento, Despesas, Lucro líquido, Ticket médio e Comissões | - |
| contas_a_pagar | Tabela | Lista de despesas próximas do vencimento com alerta visual | - |

| **Comandos** | **Destino** | **Tipo** |
| --- | --- | --- |
| Filtrar / Exportar relatório | Fim do Processo 4 | default |

##### 3.3.4.3 Wireframes (user tasks)

As telas administrativas correspondentes às atividades deste processo (Dashboard, Financeiro, Caixa e Vendas, e Relatórios) estão detalhadas na seção [6. Interface do Sistema](../6-Interface-Sistema.md).
