## Nome do projeto: secretaria_ppgi

## Integrantes Grupo 2
Nome | Matrícula | Sprint 1 | Sprint 2 | Sprint 3
--- | --- | --- | --- | ---
Aécio Fernandes Galiza Magalhães | 150115121 | Scrum Master | Developer | Developer
Gabriel Preihs Benvindo de Oliveira | 170103595 | Developer | Product Owner | Scrum Master
Gabriel Rocha Fontenele | 150126760 | Product Owner | Scrum Master | Developer
Lucas Raphael Ferreira de Miranda | 180046799 | Developer | Developer | Product Owner


## Escopo: Credenciamento de Professores
Funcionalidades | Pontuação
--- | ---
[#19](https://github.com/EngSwCIC/secretaria_ppgi/issues/19) Como um administrador, para que eu possa credenciar os professores, eu gostaria de definir o prazo de credenciamento dos professores | 1
[#20](https://github.com/EngSwCIC/secretaria_ppgi/issues/20) Como um administrador, para que eu possa credenciar os professores, eu gostaria de disponibilizar os requisitos necessários para o credenciamento | 2
[#21](https://github.com/EngSwCIC/secretaria_ppgi/issues/21) Como um professor, para que eu possa me credenciar, eu gostaria de abrir uma solicitação de credenciamento | 1
[#23](https://github.com/EngSwCIC/secretaria_ppgi/issues/23) Como um administrador, para que eu possa credenciar os professores, eu gostaria de aceitar/recusar uma solicitação de credenciamento | 3


## Modelo do Banco
![BD](https://raw.githubusercontent.com/gpreihs/secretaria_ppgi/newdbnew/public/credenciamento_mer8.png)

Classe | Regras de negócio implementadas
--- | ---
Requisitos | Apenas administradores podem criar, alterar ou excluir requisitos. <br /> Cada registro de requisitos tem nome único (não deve haver repetição).
Processos (Solicitações de Credenciamento) | Apenas usuários logados podem criar processos (em espera para avaliação). <br /> Apenas administradores podem editar (aprovar ou rejeitar) ou excluir processos. <br /> Processos só poderão ser criados quando um ou mais documentos forem anexados. <br /> Um processo aprovado gera apenas um registro de credenciamento.
Credenciamentos | Credenciamentos são criados automaticamente após aprovação de um processo. <br /> A data final (prazo) do período de vigência deve ser superior à data inicial.


## Complexidade Ciclomática
   Todos os métodos possuem complexidade < 10, conforme é possível analisar na pasta _Saikuro_.

## ABC Score
 Encontra-se na pasta _ABC_Score_, com complexidade por método < 20, conforme especificado.

## Cobertura dos testes
 Contido nas pastas _spec_ e _coverage_, especifica que a cobertura é  > 90% em todas as _controllers_ e _models_.

## Happy e Sad Path
 Contidos nas pastas _spec_ e _features_, todos os casos de testes possíveis possuem o _Happy_ quanto o _Sad Path_.

## Documentação do código
 Documentação localizada na pasta _doc_, realizada com o _RDoc_. Os métodos contém suas respectivas descrições, argumentos, valores recebidos e possíveis efeitos colaterais.
