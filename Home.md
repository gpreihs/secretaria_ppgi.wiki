## Nome do projeto: secretaria_ppgi

## Integrantes Grupo 2
Nome | Matrícula | Função
--- | --- | ---
Aécio Fernandes Galiza Magalhães	| 150115121 | Developer
Gabriel Preihs Benvindo de Oliveira	| 170103595 | Product Owner
Gabriel Rocha Fontenele | 150126760 | Scrum Master
Lucas Raphael Ferreira de Miranda | 180046799 | Developer


## Escopo: Credenciamento de Professores
Descrição | Pontos
--- | ---
Disponibilizar os documentos/requisitos necessários para o processo de credenciamento | 3
Abrir uma solicitação de credenciamento enviando os documentos requeridos | 1
Aceitar/recusar uma solicitação de credenciamento | 2
Definir o prazo de credenciamento de professores para o PPGI | 1

## Funcionalidades desenvolvidas

Descrição | Responsável
--- | ---
[#19](https://github.com/EngSwCIC/secretaria_ppgi/issues/19) Como um administrador, para que eu possa credenciar os professores, eu gostaria de definir o prazo de credenciamento dos professores | Aécio Fernandes
[#20](https://github.com/EngSwCIC/secretaria_ppgi/issues/20) Como um administrador, para que eu possa credenciar os professores, eu gostaria de disponibilizar os requisitos necessários para o credenciamento | Gabriel Preihs
[#21](https://github.com/EngSwCIC/secretaria_ppgi/issues/21) Como um professor, para que eu possa me credenciar, eu gostaria de abrir uma solicitação de credenciamento | Lucas Miranda
[#23](https://github.com/EngSwCIC/secretaria_ppgi/issues/23) Como um administrador, para que eu possa credenciar os professores, eu gostaria de aceitar/recusar uma solicitação de credenciamento | Gabriel Fontenele

![BD](https://raw.githubusercontent.com/gpreihs/secretaria_ppgi/newdbnew/public/credenciamento_mer8.png)

Grupo | Arquivos
--- | ---
Features | abrir_solicitacao_credenciamento.feature <br />  credenciamento_periodo.feature; <br /> gerenciar_solicitacoes_credenciamento.feature; <br />requisitos_necessarios.feature;<br /> credenciamento_professores_steps.rb;
Models | accreditation.rb; <br /> application_record.rb; <br />requirement.rb; <br />sei_process.rb <br />user.rb
Controllers | <br />accreditations_controller.rb; <br />application_controller.rb;<br /> home_controller.rb; <br />requirements_controller.rb;<br /> sei_processes_controller.rb