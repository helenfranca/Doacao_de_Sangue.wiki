### Definição do Escopo

#### Tipo de Requisitos<br>

| Funcionais | Prioridades (MoSCoW)|
|---------|---------|
| O sistema deve notificar ao possível doador o hemocentro mais próximo para a doação - mudar aqui |    M     |
| O sistema deve permitir ao possível doador deve realizar cadastro com dados básicos como nome completo, data de nascimento, email, sexo, tipo e fator sanguíneo, se já realizou alguma doação e quando foi a última vez, já fez transfusão de sangue e há quanto tempo, se já teve alguma das doenças que impossibilita a doação (Malária, HIV, Hepatite B e/ou C), se já usou droga ilícita injetável - Separar os papéis e dados |    M     |
| O sistema deve permitir o administrador cadastrar o hemocentro (email, nome, telefone, endereço, capacidade do banco de sangue, cnpj, horários e dias de funcionamento) - Revisar os dados -> CNAES |    M     |
| O sistema deve validar a doação de um usuário - Incluir o hemocentro confirmar |    M     |
| O sistema deve permitir o possível doador pesquisar o hemocentro |    C    |
| O sistema deve informar quando o possível doador está apto para doar |    S     |
| X O possível doador deve permitir que o sistema tenha acesso a sua localização (GPS) |    M    |
| X O sistema deve contabilizar pontos para o doador a cada nova doação |    W    |
| X O sistema deve permitir ao possível doador montar grupos de doadores |    W    |
| O sistema deve informar ao possível doador os impedimentos temporários para a doação |    S     |
| O sistema deve informar ao possível doador os impedimentos definitivos para a doação |    S     |
| O sistema deve calcular o prazo para próxima doação |    C     |
| O sistema deve ser capaz de receber doações de usuários |    M     |
| X O sistema deve validar pagamentos via cartão de crédito |    M     |
| O sistema deve permitir ao hemocentro atualizar as informações do banco de sangue - informações da demanda| M |
| O sistema deve permitir ao cliente realizar compras |    M     |
| O sistema deve permitir ao administrador cadastrar produtos |    M     |
| O sistema deve permitir ao cliente buscar produtos  |    S     |
| O sistema deve permitir ao cliente realizar o pagamento da compra |    M     |
|         |         |

Obs: Entrega


| Não Funcionais | Prioridades (MoSCoW)|Categoria|
|---------|---------|---------|
| O possível doador deverá ser notificado por meio de email.|   M    |Usabilidade|
| O sistema deve funcionar em plataformas web responsivo (Google Chrome 52 ou superior)    |    S    |Portabilidade|
| O sistema deve ser integrado com o serviço de mapas (Ex: Google Maps)      |    W    | Usabilidade |
| Os dados devem ser confidenciais |    M     | Segurança |
| O sistema deve se manter disponível para uso a todo momento para efetuar um serviço solicitado por algum usuário |    M     | Disponibilidade|
| O sistema deve ser tolerante a falhas de processos  |    M     | Confiabilidade |
| O sistema deve manter a integridade dos dados armazenados em seu banco de dados  |    M     | Segurança |
| O sistema deve realizar autenticação do usuário  |    M     | Segurança |
| O sistema deve ser de simples navegação para até o mais leigo dos usuários  |    S     | Usabilidade |
| O sistema deve atender as heuristícas de Nielsen |    S     | Usabilidade/Segurança/Confiabilidade |
| O sistema deve ser integrado ao sistema de pagamento PayPal |    M    | Segurança|
|       |         | |

| Regras de Negócio |
|---------|
| O doador só poderá repetir a doação a cada 60 dias para homens e 90 dias para mulher. Entretanto, recomenda-se que o homem doe até 4 vezes por ano e a mulher até 3 vezes por ano.|
| X O possível doador deve ter no mínimo de 50kg.|
| Uma pessoa pode ter apenas uma conta registrada com seu CPF |
| O possível doador deve ter idade entre 16 e 69 anos, desde que a primeira doação tenha sido feita até 60 anos.|
| O possível doador não pode ter passado por um quadro de hepatite após os 11 anos de idade   |
| O possível doador não pode ter evidência clínica ou laboratorial das seguintes doenças transmissíveis pelo sangue:  Hepatites B e C, AIDS (vírus HIV), doenças associadas aos vírus HTLV I e II e Doença de Chagas |
| O possível não pode ter feito uso de drogas ilícitas injetáveis        |
| O possível doador não pode ter contraído malária |
| O sistema cancela a compra caso o pagamento não seja efetuado |
|         |

#### Atributos de qualidade e táticas<br>

| Segurança | Solução |
|---------|---------|
| Autenticar Usuários | Senhas com caracteres especiais |
| Confidencialidade dos dados | Dados relativos aos usuários do sistema, devem ser mantidos criptografados pelo sistema |
| Integridade dos dados | Os dados mantidos nos servidores não devem ser redundantes ou falhos |

|Confiabilidade | Solução |
|---------|---------|
| Processo Monitor | Assim que uma falha em um processo qualquer for detectada, este processo finalizará o processo com erro, e irá criar uma nova instância do mesmo|
| Remoção do serviço | Ao detectar um componente que mostra sinais de que irá falhar, este componente será removido do sistema afim de prevenir a sua indisponibilidade |

| Usabilidade | Solução |
|---------|---------|
| Inteligibilidade | O sistema seguirá um padrão de interface que permitirá até ao mais leigo entender onde está na aplicação e o que está fazendo |
| Padrão de cores e layout| Os padrões de cores e layout não devem causar estranhamento entre os usuários do sistema|
| Responsividade | O sistema será responsivo, deverá se adequar a diferentes tipos de tela|
| Proteção contra erros | Ocorrerá uma validação nos campos que o usuário inserir dados, com a finalidade de reduzir o acontecimento de erros e o possível frustração do usuário|

| Portabilidade | Solução |
:---------|---------|
| Web |O sistema deve ser capaz de operar responsivamente em uma plataforma web |