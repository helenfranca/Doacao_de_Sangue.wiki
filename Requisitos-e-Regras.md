### Definição do Escopo

#### Tipo de Requisitos<br>

| Funcionais | Prioridades (MoSCoW)|
|---------|---------|
| O sistema deve notificar ao possível doador o hemocentro mais próximo para a doação |    M     |
| O sistema deve permitir ao possível doador deve realizar cadastro com dados básicos como nome completo, data de nascimento, email, sexo, tipo e fator sanguíneo, peso, se já realizou alguma doação e quando foi a última vez, já fez transfusão de sangue e há quanto tempo, se já teve alguma das doenças que impossibilita a doação (Malária, HIV, Hepatite B e/ou C), se já usou droga ilícita injetável |    M     |
| O sistema deve permitir o administrador cadastrar o hemocentro (email, nome, telefone, endereço, capacidade do banco de sangue, cnpj, horários e dias de funcionamento) |    M     |
| O sistema deve validar a doação de um usuário |    M     |
| O sistema deve permitir o possível doador pesquisar o hemocentro mais próximo      |    C    |
| O sistema deve informar quando o possível doador está apto para doar |    S     |
| O possível doador deve permitir que o sistema tenha acesso a sua localização (GPS) |    M    |
| O sistema deve contabilizar pontos para o doador a cada nova doação |    W    |
| O sistema deve permitir ao possível doador montar grupos de doadores |    W    |
| O sistema deve informar ao possível doador os impedimentos temporários para a doação |    S     |
| O sistema deve informar ao possível doador os impedimentos definitivos para a doação |    S     |
| O sistema deve calcular o prazo para próxima doação |    C     |
| O sistema deve ser capaz de receber doações de usuários |    M     |
| O sistema deve validar pagamentos via cartão de crédito |    M     |
| O sistema deve permitir ao hemocentro atualizar as informações do banco de sangue |    M     |
|         |         |
| Monetização (PicPay)/Parceiros|         |
|         |         |

| Não Funcionais | Prioridades (MoSCoW)|Categoria|
|---------|---------|---------|
| O possível doador deverá ser notificado por meio de web push notification / push notification / email.|   S    |Usabilidade|
| O sistema deve funcionar em plataformas web responsivo (Google Chrome 52 ou superior)    |    S    |Portabilidade|
| O sistema deve ser integrado com o serviço de mapas (Ex: Google Maps)      |    S    | Usabilidade |
| O sistema deve ser de fácil usabilidade até para os mais leigos, permitindo a rápida execução de tarefas e à redução de erros no uso do sistema.      |    M    | Usabilidade |
| Os dados devem ser confidenciais |    S     | Segurança |
| O sistema deve se manter disponível para uso a todo momento para efetuar um serviço solicitado por algum usuário |    M     | Disponibilidade| |
| O sistema deve ser tolerante a falhas de processos  |    M     | Confiabilidade |
| O sistema deve manter a integridade dos dados armazenados em seu banco de dados  |    M     | Segurança |
| O sistema deve se manter disponível  |    M     | Segurança |
| O sistema deve realizar autenticação do usuário  |    S     | Segurança |
| O sistema deve ser de simples navegação para até o mais leigo dos usuários  |    M     | Usabilidade |
|       |         | |
|       |         | |


| Regras de Negócio |
|---------|
| O doador só poderá repetir a doação a cada 60 dias para homens e 90 dias para mulher. Entretanto, recomenda-se que o homem doe até 4 vezes por ano e a mulher até 3 vezes por ano.|
| O possível doador deve ter no mínimo de 50kg.|
| Uma pessoa pode ter apenas uma conta registrada com seu CPF |
| O possível doador deve ter idade entre 16 e 69 anos, desde que a primeira doação tenha sido feita até 60 anos.|
| O possível doador não pode ter passado por um quadro de hepatite após os 11 anos de idade   |
| O possível doador não pode ter evidência clínica ou laboratorial das seguintes doenças transmissíveis pelo sangue:  Hepatites B e C, AIDS (vírus HIV), doenças associadas aos vírus HTLV I e II e Doença de Chagas |
| O possível não pode ter feito uso de drogas ilícitas injetáveis;         |
| O possível doador não pode ter contraído malária |
| O sistema deve contabilizar pontos ao doador somente após a doação ser confirmada |
|         |
|         |


<br><br>Critérios: 
(É claro? É objetivo? É testável? Está padronizado? Não é ambíguo? Não é conflitante? É inucamente identificado?)