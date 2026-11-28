# Especificações do Projeto

# Especificações do Projeto

Esta seção apresenta a definição do projeto sob a perspectiva dos usuários da Barbearia Seu Mustache, transformando as necessidades identificadas durante o levantamento do problema em requisitos para o desenvolvimento do software. Para isso, serão utilizadas técnicas de análise de requisitos e modelagem centrada no usuário, incluindo personas, histórias de usuário, requisitos funcionais, requisitos não funcionais e restrições do projeto. Esses artefatos servirão como base para orientar o desenvolvimento da solução e garantir seu alinhamento com as necessidades do negócio.

## Personas

# Personas

## Persona 1 – Proprietário da Barbearia

**Nome:** Marcelo Silva  
**Idade:** 38 anos  
**Profissão:** Barbeiro e proprietário

Marcelo é responsável pela administração da Barbearia Seu Mustache. Além de realizar atendimentos, ele gerencia as finanças, divulga os serviços nas redes sociais e mantém contato com os clientes. Possui conhecimento intermediário em tecnologia e utiliza frequentemente aplicativos como WhatsApp, Instagram e internet banking.

**Objetivos:**
- Organizar melhor as informações do negócio.
- Acompanhar resultados financeiros.
- Melhorar o relacionamento com os clientes.

**Dores:**
- Informações dispersas em diferentes plataformas.
- Dificuldade para acompanhar o desempenho da empresa.
- Pouco controle sobre indicadores do negócio.

---

## Persona 2 – Barbeiro Colaborador

**Nome:** Gabriel Santos  
**Idade:** 25 anos  
**Profissão:** Barbeiro

Gabriel atua diretamente no atendimento aos clientes e utiliza tecnologias digitais principalmente por meio do smartphone. Busca praticidade no acesso às informações necessárias para o trabalho e prefere ferramentas simples e intuitivas.

**Objetivos:**
- Facilitar a rotina de atendimento.
- Ter acesso rápido às informações dos clientes.
- Reduzir tarefas administrativas manuais.

**Dores:**
- Falta de organização das informações.
- Dependência de diferentes canais para obter dados.
- Dificuldade em acompanhar atividades do dia a dia.

---

## Persona 3 – Cliente da Barbearia

**Nome:** Lucas Oliveira  
**Idade:** 27 anos  
**Profissão:** Analista Administrativo

Lucas é um cliente que utiliza frequentemente serviços digitais em seu cotidiano. Está acostumado a obter informações rapidamente por meio do celular e valoriza praticidade e comodidade no relacionamento com empresas.

**Objetivos:**
- Encontrar informações sobre a barbearia com facilidade.
- Acompanhar novidades e promoções.
- Entrar em contato com rapidez quando necessário.

**Dores:**
- Dificuldade em localizar informações atualizadas.
- Comunicação descentralizada em diversos canais.
- Pouca praticidade para acompanhar serviços e novidades.
## Histórias de Usuários

# Histórias de Usuário

As histórias de usuário foram elaboradas a partir da análise das personas identificadas para a Barbearia Seu Mustache, buscando representar as principais necessidades dos usuários em relação à solução proposta.

## Gestão da Barbearia

| EU COMO... | QUERO/PRECISO... | PARA... |
|------------|------------------|----------|
| Proprietário | Cadastrar clientes | Manter as informações organizadas e acessíveis |
| Proprietário | Registrar os atendimentos realizados | Acompanhar os serviços prestados pela barbearia |
| Proprietário | Cadastrar os serviços oferecidos | Manter atualizado o portfólio de serviços |
| Proprietário | Consultar relatórios gerenciais | Acompanhar o desempenho do negócio |
| Proprietário | Visualizar indicadores da barbearia | Apoiar a tomada de decisões |

## Atendimento e Operação

| EU COMO... | QUERO/PRECISO... | PARA... |
|------------|------------------|----------|
| Barbeiro | Consultar informações dos clientes | Realizar um atendimento mais eficiente |
| Barbeiro | Visualizar os serviços disponíveis | Facilitar o atendimento ao cliente |
| Barbeiro | Registrar informações dos atendimentos | Manter os dados da barbearia atualizados |

## Relacionamento com Clientes

| EU COMO... | QUERO/PRECISO... | PARA... |
|------------|------------------|----------|
| Cliente | Consultar informações da barbearia | Conhecer horários, localização e formas de contato |
| Cliente | Visualizar os serviços oferecidos | Escolher o serviço desejado |
| Cliente | Acompanhar promoções e novidades | Ficar informado sobre oportunidades oferecidas pela barbearia |
| Cliente | Entrar em contato com a barbearia facilmente | Esclarecer dúvidas e obter informações rapidamente |
> **Links Úteis**:
> - [Histórias de usuários com exemplos e template](https://www.atlassian.com/br/agile/project-management/user-stories)
> - [Como escrever boas histórias de usuário (User Stories)](https://medium.com/vertice/como-escrever-boas-users-stories-hist%C3%B3rias-de-usu%C3%A1rios-b29c75043fac)
> - [User Stories: requisitos que humanos entendem](https://www.luiztools.com.br/post/user-stories-descricao-de-requisitos-que-humanos-entendem/)
> - [Histórias de Usuários: mais exemplos](https://www.reqview.com/doc/user-stories-example.html)
> - [9 Common User Story Mistakes](https://airfocus.com/blog/user-story-mistakes/)



## Requisitos

# Requisitos do Projeto

Para definir a prioridade dos requisitos foi utilizada a técnica **MoSCoW**, considerando a importância de cada funcionalidade para atender às necessidades da Barbearia Seu Mustache. Os requisitos classificados como alta prioridade são indispensáveis para o funcionamento da solução, enquanto os de média e baixa prioridade agregam valor, mas não comprometem o objetivo principal do sistema.

## Requisitos Funcionais

| ID | Descrição do Requisito | Prioridade |
|------|-------------------------|------------|
| RF-001 | Permitir o cadastro e gerenciamento de clientes. | ALTA |
| RF-002 | Permitir o cadastro e gerenciamento dos serviços oferecidos pela barbearia. | ALTA |
| RF-003 | Permitir o registro de atendimentos realizados. | ALTA |
| RF-004 | Exibir informações institucionais da barbearia, como endereço, contato e horários de funcionamento. | ALTA |
| RF-005 | Permitir a divulgação de promoções, novidades e serviços. | MÉDIA |
| RF-006 | Permitir a consulta do histórico de atendimentos dos clientes. | MÉDIA |
| RF-007 | Gerar relatórios gerenciais sobre clientes e serviços realizados. | MÉDIA |
| RF-008 | Disponibilizar painel com indicadores básicos para acompanhamento do negócio. | BAIXA |

## Requisitos Não Funcionais

| ID | Descrição do Requisito | Prioridade |
|------|-------------------------|------------|
| RNF-001 | O sistema deve possuir interface responsiva para utilização em computadores, tablets e smartphones. | ALTA |
| RNF-002 | O sistema deve apresentar navegação simples e intuitiva. | ALTA |
| RNF-003 | O tempo de resposta das operações do sistema deve ser inferior a 3 segundos. | MÉDIA |
| RNF-004 | O sistema deve garantir a segurança e integridade dos dados cadastrados. | ALTA |
| RNF-005 | O sistema deve estar disponível através da internet utilizando navegadores modernos. | MÉDIA |
| RNF-006 | O sistema deve permitir manutenção e atualização sem comprometer os dados existentes. | BAIXA |

## Restrições

# Restrições do Projeto

As principais restrições identificadas para o desenvolvimento da solução estão apresentadas na tabela a seguir.

| ID | Restrição |
|----|-----------|
| RE-001 | O projeto deverá ser entregue até o final do semestre letivo da disciplina. |
| RE-002 | Não será desenvolvido um módulo de backend, limitando a aplicação a funcionalidades que possam ser implementadas sem processamento em servidor próprio. |
| RE-003 | O desenvolvimento será realizado pelos integrantes do grupo, dentro da carga horária disponível para o projeto. |
| RE-004 | A solução deverá utilizar tecnologias compatíveis com os conhecimentos adquiridos durante o curso. |
| RE-005 | O escopo do projeto ficará restrito às necessidades da Barbearia Seu Mustache identificadas durante o levantamento de requisitos. |

Essas restrições definem os limites técnicos, acadêmicos e operacionais do projeto, servindo como referência para as decisões de desenvolvimento e para o planejamento das funcionalidades da solução.
