## Nome do projeto: secretaria_ppgi

## Integrantes Grupo 2
Nome | Matrícula | Função
--- | --- | ---
Aécio Fernandes Galiza Magalhães | 150115121 | Developer
Gabriel Preihs Benvindo de Oliveira | 170103595 | Product Owner
Gabriel Rocha Fontenele | 150126760 | Scrum Master
Lucas Raphael Ferreira de Miranda | 180046799 | Developer


## Escopo: Credenciamento de Professores
Funcionalidades | Pontuação
--- | ---
[#19](https://github.com/EngSwCIC/secretaria_ppgi/issues/19) Como um administrador, para que eu possa credenciar os professores, eu gostaria de definir o prazo de credenciamento dos professores | 1
[#20](https://github.com/EngSwCIC/secretaria_ppgi/issues/20) Como um administrador, para que eu possa credenciar os professores, eu gostaria de disponibilizar os requisitos necessários para o credenciamento | 2
[#21](https://github.com/EngSwCIC/secretaria_ppgi/issues/21) Como um professor, para que eu possa me credenciar, eu gostaria de abrir uma solicitação de credenciamento | 1
[#23](https://github.com/EngSwCIC/secretaria_ppgi/issues/23) Como um administrador, para que eu possa credenciar os professores, eu gostaria de aceitar/recusar uma solicitação de credenciamento | 3


## Modelo do Banco
![BD](https://raw.githubusercontent.com/gpreihs/secretaria_ppgi/newdbnew/public/credenciamento_mer8.png)

Entidade | Regras de negócio
--- | ---
Requisitos | Apenas administradores podem criar, alterar ou excluir requisitos. <br /> Cada registro de requisitos tem nome único (não deve haver repetição).
Processos (Solicitações de Credenciamento) | Apenas administradores podem aprovar ou rejeitar processos. <br /> Apenas administradores podem excluir processos. <br /> Processos só poderão ser criados quando um ou mais documentos forem anexados. <br /> Um processo aprovado gera apenas um registro de credenciamento.
Credenciamentos | Credenciamentos são criados automaticamente após aprovação de um processo. <br /> A data final (prazo) do período de vigência deve ser superior à data inicial.

Grupo | Arquivos
--- | ---
Features | abrir_solicitacao_credenciamento.feature <br />  credenciamento_periodo.feature <br /> gerenciar_solicitacoes_credenciamento.feature <br />requisitos_necessarios.feature<br /> credenciamento_professores_steps.rb <br /> env.rb
Models | accreditation.rb <br /> application_record.rb <br />requirement.rb <br />sei_process.rb <br />user.rb
Controllers | accreditations_controller.rb <br />application_controller.rb<br /> home_controller.rb <br />requirements_controller.rb<br /> sei_processes_controller.rb