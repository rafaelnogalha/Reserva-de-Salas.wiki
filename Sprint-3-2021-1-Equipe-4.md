### Equipe
#### Membros:
* Gustavo Tomás de Paula - 19/0014148
* Leonardo Alves Riether - 19/0032413
* Marcus Vinicius Oliveira de Abrantes - 190034084
* Rafael Henrique Nogalha de Lima  - 19/0036966
* Tong Zhou - 190038764

### Branch de desenvolvimento contida todas as funcionalidades implementadas
* features/status

### Papéis de cada membro durante a Sprint
#### Scrum Master
* Rafael Henrique Nogalha de Lima
#### Product Owner
* Tong Zhou
#### Demais Membros
* Leonardo Alves Riether
* Marcus Vinicius Oliveira de Abrantes
* Gustavo Tomás de Paula

### Funcionalidades Desenvolvidas
Arquivos `app/views/all_appointments.html.erb`, `app/views/status.js.erb`, `app/controllers/appointments_controller.rb` contendo a implementação para a issue (Tela de aprovação de agendamentos com formulários dinâmicos #131). Além disso, arquivos `spec/views/appointments/all_appointments_spec.rb` e `features/step_definitions/appointments/status_reserva_steps.rb` foram refatorados.

#### Código final adaptado aos seguintes pontos:
##### Complexidade ciclomática < 10 por método
- https://github.com/metricfu/Saikuro
##### ABC Score < 20 por método
- https://github.com/whitesmith/rubycritic
##### Cobertura dos testes (RSpec) > 90%
- https://github.com/colszowka/simplecov
##### Happy Path e Sad Path nas features do Cucumber
##### Documetação do código com RDoc
- https://github.com/ruby/rdoc

#### Responsável(s) por cada funcionalidade
* Quando "Estado muda para aprovado"
Gustavo Tomás de Paula
* Quando "Estado muda para reprovado"
Rafael Henrique Nogalha de Lima
* Quando "Estado solicitado"
Tong Zhou
* Quando "Estado aprovado persiste ao recarregar a página"
Leonardo Alves Riether
* Quando "Quando o status for reprovado"
Marcus Vinicius Oliveira de Abrantes


### Regras De Negócio
* Cada integrante do grupo trabalhou em um teste.

### Política de branching utilizada pelo grupo
* Antes de começar as modificações era dado um `git pull`
* Antes de efetuar qualquer commit era dado um `git pull` e/ou `git stash`
* Se fosse verificado qualquer conflito de merge era necessário comunicar-se com o grupo

### Pontuação de Histórias do Usuário(_velocity_)
* TESTE 1 - 1P
* TESTE 2 - 1P
* TESTE 3 - 1P
* TESTE 4 - 1P
* TESTE 5 - 1P

