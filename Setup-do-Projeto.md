## Git
- Instale o [git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git), em sua versão mais recente
- Abra o terminal e navega para a pasta que você deseja colocar o repositório do projeto
    - Rode o comando `git clone https://github.com/Interpret-APP/tcc_cco.wiki.git` 

# PostgreSQL
- As instruções de instação podem ser encontradas no [link](https://www.postgresql.org/download/), pois variam de acordo com o seu sistema operacional
- As instruções de como começar a trabalhar com o Postgres podem ser encontradas no [link](https://www.postgresqltutorial.com/postgresql-getting-started/)

## Node.js

- O projeto utiliza a versão 16.14.2 do Node.js
    - Atualmente essa é a versão LTS
- O projeto utiliza a versão 8.5.0 do npm 

#### Métodos de download

##### Recomendado
- Fazer a instalção por meio do `asdf`, assim conseguimos ter mais de uma versão do Node.js instalada em nossas máquinas
    - Faça a instalação do [asdf](http://asdf-vm.com/guide/getting-started.html#core-installation-complete) 
        - A instalação varia de acordo com o tipo de sistema operacional e terminal utilizados 
    - Faça a instação do node via asdf. A instalação é padrão para todos os sistemas operacinais. Listei o passo a passo abaixo, mas caso prefira, pode seguir o tutorial pelo [site](https://github.com/asdf-vm/asdf-nodejs)
        - `asdf plugin add nodejs https://github.com/asdf-vm/asdf-nodejs.git`
        - `asdf install nodejs 16.14.2`
        -  Para tornar essa versão do node.js global utilize o comando
            - `asdf global nodejs 16.14.2`  
        -  Caso prefira utilizar essa versão do Node.js somente no projeto atual, utilize o comando
            - `asdf local nodejs 16.14.2`  
        - Confira se a versão correta está sendo executada por meio do comando:
            - `node --version`  (v16.14.2) 
##### Alternativo
- Fazer o download da versão 16.14.2 pelo próprio site do Node.js 
    - https://nodejs.org/en/

### npm
- Execute o comando
    - `npm --version`
- Caso a versão impressa seja diferente da `8.5.0`, rode o comando
    - `npm install npm@8.5.0 -g` 

## Back-end

- `cd back-end/`
- `npm i` (o comando é apenas necessário antes de rodar o servidor pela primeira vez, ou após atualizarmos a versão de alguma biblioteca, ou adicionar uma biblioteca nova ao projeto)
- Faça download dos arquivos `.env` através do [link](https://drive.google.com/drive/folders/1JZTNsiVrzEWFmvPWtYvG8mYS8WBMNOtK?usp=sharing) e o salve dentro de `/back_end`
    - Peça permissão para acessar o arquivo do drive!
    - Talvez seja necessário altera o arquivo `.env` de acordo com seu usuário, senha e database do seu banco postgres rodando localmente ;)
- Para iniciar o servidor
    - com o banco local, modo desenvolvimento: `npm run start:dev`
    - com o banco da staging, modo homologação: `npm run start:staging`
    - com o banco da produção, modo produção: `npm run start:prod`
- O servidor estará up na porta 3000

## Mobile
- `npm install -g @ionic/cli@6.19.0` (o comando é necessário apenas no primeiro setup)
- `cd mobile/Interpretari/`
- `npm i` (o comando é necessário apenas no primeiro setup, ou após atualizarmos a versão de alguma biblioteca, ou adicionar uma biblioteca nova ao projeto)
- `ionic serve`
- O servidor estará up na porta 8100

## Front-web
- `npm install -g @angular/cli@13.3.2` (o comando é necessário apenas no primeiro setup)
- `cd front_web/Interpretari/`
- `npm i` (o comando é necessário apenas no primeiro setup, ou após atualizarmos a versão de alguma biblioteca, ou adicionar uma biblioteca nova ao projeto)
- `ng serve`
- O servidor estará up na porta 4200
