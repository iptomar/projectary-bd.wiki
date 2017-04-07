# Bem Vindos ao Wiki do projectary-bd !!!

Este documento ser como auxiliar ao Entendimento da Base de Dados relativa ao Projecto 02-04-2017

# Como funciona o Wiki do projectary-bd

Muito simples o sistema de Base de Dados é documentado aqui em linguagem simples, corrente e nada erudita. O Modelo de Base está construído no ficheiro projectary-bd-dump.sql e desse ficheiro facilmente é feita a base de dados "projectary" que é que vamos utilizar. 
 
Existe já uma imagem do modelo ou diagrama da base de dados "projectary" em **projectary-bd_layout2.png**. Aconselho que abram o ficheiro e intrepretem o que lá se encontra com a auxilio deste Wiki.

Ou seja numa fase inicial devem olhara para o **projectary-bd_layout2.png** em conjunto com este Wiki. 

**Força AINDA ESTAS COMIGO !!! ABRE O projectary-bd layout2.png **



**AINDA AI ABRE O projectary-bd layout2.png !!!**




## Mão na massa

Como podes ver **projectary-bd layout2.png** tens uma base de dados com imensas tabelas!!!

Na verdade são 21 tabelas, mas não te assustes, isto tudo esmiuçado não passa de papinha feita se me acompanhares. 

Primeiras coisas primeiro. 

Tens utilizadores certo?

Então, esses utilizadores estão representados em users. Mas também estão representados em student, teacher e admin.
Ou seja um utilizador pode representar diferentes papeis em diferentes contextos. 

Ou seja aqui o teu utilizador é uma entidade livre é uma entidade que pode desenpenhar qualquer papel estudante, professor, administrador (ou visitante).

**Ainda ai estas ???** 

Olha repara-me por exemplo no groupentity, é o agregar de vários utilizadores esses utilizadores com várias papeis representados entre si formam o conjunto de pessoas que são necessárias para construir o projecto. 

Agora repara numa coisa volta por favor ao teu **projectary-bd layout2.png** ...

**Repara** que tens todas e estas tabelas incluindo até a tabela **project** (para projectos) estão todas ligadas á tabela entity a tabela **entity** a tabela **entity** é a **novidade** das bases de dados convencionais que tens vindo a ver até agora.


## Entity o que aporta aprender e memorizar

### O Conector de todas as tabelas 

Tu que estavas habitado a lenga, lenga antiguinha de á e tal um _Uma Caixa_ está para várias _Batatas_ . Ou como já deves ter ouvido um várias _Compras_ tem variados _Artigo_ . Funciona mas o **core deste modelo** está centrado na **entity** . 

### Gestor de versões

A **entity** é como uma _foto_ ou um _estado_ se queiras da tua base dados. Confuso???

Pensa em situações **esquesitas** e **caricatas** do género: 

Ah e tal e se um aluno for noutra dada circunstancia professor?

Ou, se um projecto tiver professores de escolas diferentes?

**UPS!!!** 

Os métodos que tu conhecias de um para vários, ou vários para vários ou um para um, deixam de fazer sentido aqui. Se pensares bem a sua implementação é mais **complexa** e **dificil intrepretacao** .

### Paulo trás-nos implementa a novidade

A novidade tecnologica que o **Paulo** implementou a **entity** permite que tu comeces a pensar na tua base de dados a partir das tuas tabelas fundamentais como project, users, student, teacher, admin, application (canditatura), grouppentity, etc; todas conectadas a **entity**.

### Simplifica !!! 

A entity permite coisas do genero, ora deixa-me cá perguntar a minha base de dados quais são todas as entidades com que um utilizador se relaciona directamente... se for um aluno talvez o projecto em que esteve envolvido, os seus colegas, os professor que o orientaram.

**E se se for um professor???*** em quantos projectos já teve envolvido???

Para isso pesquisa-se por exemplo no campo de entidade da tabela **groupentity** quantas vezes a entidade professor aparece referenciada....


### Pensa diferente

Agora as outras páginas que vais encontras neste Wiki vão descrever em detalhe o funcionamento de cada tabela e procedimentos por agora...

02-04-2017

### Duvidas são bem vindas





