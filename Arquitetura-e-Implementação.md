## Plataforma de implementação

O sistema em questão trata-se de um Sistema de informação e apresenta as seguintes características:
+ É um site web;
+ Envolve grande quantidade de dados e a sua gerência deve ser feita usando um banco de dados;
+ Usuários acessam os dados concorrentemente. 
+ Há uma grande quantidade de interfaces com o usuário;
+ O sistema precisa estar integrado com o sistema da administradora de cartão de crédito.

Levando-se em consideração essas características, decidiu-se implementar a loja virtual utilizando-se de:

+ **PostgreSQL** - sistema gerenciador de banco de dados objeto relacional (SGBDOR). É um projeto open source coordenado pelo PostgreSQL Global Development Group. Ele é o banco de dados livre mais avançado do mundo;

+ **TypeORM** - framework facilita o trabalho com banco de dados do modelo relacional. Ele gera as chamadas SQL e tira do programador a responsabilidade de converter manualmente os dados resultantes, tornando-o, assim, portável para qualquer banco de dados SQL;

+ **TypeScript** - linguagem de tipagem forte para escrever códigos mais organizados, aproveitando as ferramentas avançadas que o uso de uma linguagem de tipo estaticamente fornece.

+ **Node.js** - um interpretador de código JavaScript com o código aberto, focado em migrar o Javascript do lado do cliente para servidores.

+ **Nestjs** - é uma estrutura para criar aplicativos do lado do servidor Node.js eficientes e escaláveis. Ele usa JavaScript progressivo, é construído com suporte total ao TypeScript (e ainda permite que os desenvolvedores codifiquem em JavaScript puro) e combina elementos de POO;

+ **Angular** - plataforma de aplicações web de código-fonte aberto e front-end baseado em TypeScript;

+ **Css** -  mecanismo para adicionar estilo a um documento web;

+ **HTML** - linguagem de marcação utilizada na construção de páginas na Web;

+ **Bootstrap** - framework web com código-fonte aberto para desenvolvimento de componentes de interface e front-end para sites e aplicações web usando HTML, CSS e JavaScript, baseado em modelos de design para a tipografia, melhorando a experiência do usuário em um site amigável e responsivo.

+ **Heroku** - plataforma online baseada em gerenciamento de sistemas, integrando a implementação e a conexão com o servidor para rodar em aplicações modernas.

+ **ElephantSql** - é um SaaS que fornece o serviço de banco de dados PostgreSql.