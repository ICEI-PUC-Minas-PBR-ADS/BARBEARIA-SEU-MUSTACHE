### 3.3.3 Processo 3 – Controle Financeiro (AS-IS)

Este processo descreve como o controle financeiro da Barbearia Seu Mustache é conduzido atualmente, baseado em anotações manuais em caderno e controles informais. Participam do fluxo o **Cliente** e o **Financeiro (Barbeiro/Responsável)**. O processo inicia-se após a realização do atendimento e pagamento por parte do cliente, passando pelo registro manual do valor recebido, controle informal de despesas e tentativa manual de fechamento e prestação de contas do período.

##### 3.3.3.1 Modelagem BPMN

![BPMN 3 - Controle Financeiro AS-IS](../imagem/bpmn-3-financeiro-as-is.png.png "Modelo BPMN do Processo 3 - AS-IS.")

##### 3.3.3.2 Detalhamento das atividades do usuário (user tasks)

#### Detalhamento das atividades

**Realiza atendimento**

| **Campo** | **Tipo** | **Restrições** | **Valor default** |
| --- | --- | --- | --- |
| servico_realizado | Caixa de texto | Serviço executado pelo barbeiro | - |

| **Comandos** | **Destino** | **Tipo** |
| --- | --- | --- |
| Finalizar atendimento | Efetua pagamento | default |

**Efetua pagamento**

| **Campo** | **Tipo** | **Restrições** | **Valor default** |
| --- | --- | --- | --- |
| valor_pago | Número | Formato monetário (R$); maior que zero | - |
| meio_pagamento | Seleção única | Dinheiro, Pix ou Cartão | - |

| **Comandos** | **Destino** | **Tipo** |
| --- | --- | --- |
| Realizar pagamento | Registra pagamento / Recebe comprovante | default |

**Registra pagamento e Barbeiro registra o atendimento**

| **Campo** | **Tipo** | **Restrições** | **Valor default** |
| --- | --- | --- | --- |
| data_atendimento | Data | Anotado manualmente em caderno | Data atual |
| descricao_anotacao | Área de texto | Registro manual sujeito a esquecimento ou perda | - |
| valor_recebido | Número | Formato monetário (R$) | - |

| **Comandos** | **Destino** | **Tipo** |
| --- | --- | --- |
| Anotar no caderno | Controla valor | default |

**Controla valor e Realiza prestação de contas**

| **Campo** | **Tipo** | **Restrições** | **Valor default** |
| --- | --- | --- | --- |
| total_entradas | Número | Soma manual das anotações do período | 0,00 |
| total_saidas | Número | Soma manual das despesas pagas (aluguel, luz, internet) | 0,00 |
| saldo_estimado | Número | Cálculo manual sem indicadores gerenciais | 0,00 |

| **Comandos** | **Destino** | **Tipo** |
| --- | --- | --- |
| Fechar contas do mês | Fim do Processo 3 | default |

##### 3.3.3.3 Wireframes (user tasks)

*Processo atual (AS-IS) realizado manualmente em caderno físico e comprovantes avulsos, sem interface informatizada.*
