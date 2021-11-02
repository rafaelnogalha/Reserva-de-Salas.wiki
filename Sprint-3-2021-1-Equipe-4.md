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
* Complexidade ciclomática < 10 por método:
** Resultado
* ABC Score < 20 por método:
** Resultado:
* Cobertura dos testes (RSpec) > 90%:
** Resultado:
* Happy Path e Sad Path nas features do Cucumber:
** Resultado:
* Documetação do código com RDoc:
** Resultado:

#### Responsável(s) por cada funcionalidade
* Refatoração do Quando "Estado muda para reprovado" 
Gustavo Tomás de Paula
* Refatoração do Quando "Estado muda para aprovado"
Marcus Vinicius Oliveira de Abrantes
* Refatoração do Quando "Estado solicitado"
Tong Zhou
* Refatoração do Entao("a label deve mudar para {string}")
Leonardo Alves Riether
* .strftime das colunas com data e appointment.id para os ids das salas
Rafael Henrique Nogalha de Lima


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

