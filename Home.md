Relatório do Sistema





Universidade de São Paulo
Escola de Artes, Ciências e Humanidades


Soluções Web Baseada em Software Livre











Prof. Dr. Márcio Moretto Ribeiro	
Beatriz Santalucia			Nº 8061469  - Turma manhã (02)
Kaio Nakazono				Nº 5617059  - Turma noite (04) 
	



Janeiro de 2015

1 - Introdução

Tema:

O tema do nosso trabalho é “Divirta-se na web com nossos jogos online”.  


Objetivo:

O objetivo é criar um site com jogos web gratuitos para qualquer usuário utilizando apenas ferramentas livres. Criamos nossa empresa fictícia (Cubo Games) que desenvolve os jogos tanto os gratuitos (que ficam no menu Jogos) quanto corporativos, para as empresas.

2 - Metodologia

Criamos a estrutura do site em HTML e CSS para definir o visual. Criamos apenas um jogo funcional (Jogo de Memória) escrito em JavaScript seguindo o tutorial de Adam Khoury, disponível no youtube (http://www.youtube.com/watch?v=c_ohDPWmsM0). Fizemos algumas modificações no código colocando figuras de animais. Assim, em vez de mostrar apenas letras para o usuário, mostramos imagens tornando o visual mais agradável. O banco de dados utilizado foi o Mysql e seu acesso do site com o banco foi feito através do PHP. O código está disponível no controlador de versões Git Hub no link: https://github.com/bsantalucia/EP_WEB.

Banco de dados:

O banco de dados é utilizado apenas para o cadastro de novos usuários (php/ login_cadastro.php) e no login dos usuários já cadastrados (php/login.php).

Criamos o banco de dados chamado ep_web e uma tabela chamado cadastro.

Na tabela cadastro, temos 6 colunas:
-id (inteiro, primary key, auto increment): a cada usuário cadastro é definido um único id para ele.
-nome (varchar): nome do usuário
-sobrenome (varchar): sobrenome do usuário
-email (varchar, unique): e-mail do usuário, não pode repetir o mesmo e-mail
-username (varchar, unique): senha do usuário, não pode existir usernames iguais
-senha (varchar): senha do usuário
-data (date): registra a data que foi realizado o cadastro do usuário




Quando o usuário acessa o link Cadastra-se, é exibido a tela de cadastro (login_cadastro.php), onde todos os dados dos campos são armazenados na tabela cadastro. O link Login, mostra a tela de login para o usuário (login.php) e acessa a mesma tabela cadastro, fazendo uma busca do username e senha. Se o resultado for true tanto para username quanto senha, então o login foi efetuado com sucesso.

Como faço para executar o projeto? 

Para utilizar todos os recursos do site é necessário ter o servidor Apache instalado no computador. Nós utilizamos o Wamp (somente para Windows) que consiste num pacote com Apache, Mysql e PHP, todos já configurados, facilitando o desenvolvimento da aplicação. O Wamp pode ser encontrado no site http://www.wampserver.com/en/ , na aba downloads.
Caso utilize o Wamp, o projeto deve ser salvo na pasta www no diretório wamp. 

Para o Xampp (serve tanto para Windows quanto para Linux), o projeto deve ser salvo na pasta httdocs no diretório xampp. Site: https://www.apachefriends.org/pt_br/download.html

Tanto o Wamp quanto o Xammp devem ser iniciados (start). Para o Wamp devemos apenas dá um duplo clique no seu ícone. Para o Xampp, abrimos o seu painel de controle (figura 1) e apertamos o botão Start no Apache e no Mysql.


Figura 1




As páginas de cadastro e login são arquivos PHP, daí a necessidade de utilizarmos um servidor Apache. 

Devemos criar o banco de dados, para isso abrimos o phpMyAdmin (figura 2). Caso não tenha colocado senha no banco de dados, deixe o campo Palavra-passe em branco e digite apenas “root” no campo Utilizador.

Figura 2


Após entrarmos no phpMyAdmin, iremos criar o banco de dados. Para isso apenas importamos o arquivo ep_web.sql, que contém todos os comandos para a criação do banco (figura 3).

Figura 3


Depois, abrimos o browser e digitamos localhost. Selecionamos “EP_WEB” para entrar no index.html do projeto.














Obs: Caso tenha uma senha no banco de dados (Mysql), é necessário alterar o arquivo iniSis.php, colocando a senha dentro das aspas “”,  na linha 5 (figura 4).


Figura 4

Testes:

Na página de cadastro os campos nome e sobrenome não aceitam números, somente letras e espaços vazios através da função PHP preg_match().
O campo e-mail valida se o que foi digitado é realmente um e-mail, verificando o seguinte modelo: nome@servidorEmail.com. Essa validação é feita através da função nativa do próprio PHP, filter_var().

No campo username, verificamos se esse usuário já existe no banco de dados, pois username é um campo UNIQUE. Caso exista, irá aparecer ao lado do campo uma mensagem de erro.

No campo senha, limitamos em seis a quantidade de caracteres, através do atributo HTML maxleght.






3 - Resultados

Nesse trabalho implementamos o site (HTML e CSS), o jogo de memória (Javascript), o banco de dados (Mysql) e o acesso do site para o banco (PHP).

Os outros jogos que aparecem na página jogos.html são apenas demonstrativos. O único jogo criado pelo nosso grupo foi o Jogo de Memória.

Obs: O sistema de login apresentou erro quando executado no computador de um integrante do grupo, mas para outro, deu certo. Tentamos solucionar o caso, mas não soubemos do que realmente se tratava. 

O que faltou fazer?

Nossa ideia original era de que quando o usuário realizasse o login, iria aparecer seu avatar no topo da página. Cada usuário teria sua página personalizada (como no Facebook), teria acesso aos seus dados, podendo editá-los e até mesmo excluir sua conta. Não tivemos tempo hábil para isso.

Além disso, também queríamos que o usuário logado tivesse seus pontos dos jogos registrados no banco de dados, podendo ter acesso a uma página de Ranking, onde mostraria uma tabela em ordem decrescente dos pontos obtidos pelos jogadores.


4 - Conclusão

Neste trabalho tivemos a oportunidade de desenvolvermos uma empresa fictícia, utilizando a web como o foco de desenvolvimento dos nossos produtos. 

Utilizando apenas ferramentas livres, mostramos como é possível criar aplicações interessantes, como o site, o jogo de memória e o sistema de banco de dados, muito importante para a manutenção das informações do usuário.

Não conseguimos implementar tudo o que gostariamos porem o resultado final foi satisfatório e mostrou que aprendemos muito com a matéria e as ferramentas que utilizamos.