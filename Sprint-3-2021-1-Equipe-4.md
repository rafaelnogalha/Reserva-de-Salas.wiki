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
Arquivos `app/views/all_appointments.html.erb`, `app/views/status.js.erb`, `app/controllers/appointments_controller.rb` contendo a implementação para a issue (Tela de aprovação de agendamentos com formulários dinâmicos [#131](https://github.com/EngSwCIC/Reserva-de-Salas/issues/131)). Além disso, arquivos `spec/views/appointments/all_appointments_spec.rb` e `features/step_definitions/appointments/status_reserva_steps.rb` foram refatorados.

#### Código final adaptado aos seguintes pontos:
* Complexidade ciclomática < 10 por método:
* ABC Score < 20 por método:
* Cobertura dos testes (RSpec) > 90%:
* Happy Path e Sad Path nas features do Cucumber:
* Documetação do código com RDoc:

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

#### Resultados dos testes
##### Complexidade ciclomática(Saikuro)
![Complexidade ciclomática](https://i.imgur.com/oa4emG8.png)

##### ABC Score(RubyCritic)
Rodando o comando `$ rubycritic app/controllers/appointments_controller.rb` no diretório raiz do projeto podemos obter os seguintes resultados:
* Score 73.29
* Complexity 106.83
* Churn 22
* Smells 14

Entretanto, observando apenas o método `status`, observamos que esse método não possui smells e é de baixa complexidade, dado que o resultado de uma solicitação apenas é salvo e redirecionado para a view `status.js.erb`.

##### Cobertura dos testes (RSpec) 
Dos arquivos que aparecem ao rodar o comando `$sudo docker exec -t <id> rspec -c -fd spec/views/appointments/all_appointments_spec.rb`, as que que foram feitas ou modificadas pelo grupo são:

app/controllers/appointments_controller.rb	
         Covered: 24.00 %	

Neste arquivo colocamos uma função status e fizemos o ajax funcionar com format.js. 

app/models/appointment.rb
	Covered: 85.71 %

Neste arquivo colocamos apenas o def self.status_names no arquivo

As porcentagens não são ideais, no entanto a maior parte do código presente nos arquivos já estava no projeto e não foi feita pelo grupo.

### Tabela comparativa
A tabela abaixo mostra os arquivos e métodos criados nessa sprint
| Antes                      | Refatorado    |
|----------------------------|---------------|
| views/                     | arquivo `status.js.erb` |
| controllers/appointments_controller.rb | método `status` |
| views/all_appointments.html.erb  | `form_for`, nome da coluna e `strftime` |
| config/routes.rb | rota `change_status` |
| models/appointment.rb | método `self.status_names` |

### Regras De Negócio
* Cada integrante do grupo trabalhou em um teste.

### Política de branching utilizada pelo grupo
* Antes de começar as modificações era dado um `git pull`
* Antes de efetuar qualquer commit era dado um `git pull` e/ou `git stash`
* Se fosse verificado qualquer conflito de merge era necessário comunicar-se com o grupo


