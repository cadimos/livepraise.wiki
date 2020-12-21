# Instalação

O processo de instalação, foi pensando em ser o mais simples possível, mesmo para desenvolvimento. Abaixo veremos como realizar a instalação em cada plataforma suportado atualmente, sendo sempre atualizado.

## Windows

## Desenvolvimento

Para instalar em modo desenvolvimento, é necessário ter instalado o NodeJs, e suas depedências.

Realize o Clone do Repositório: 
`git clone git@github.com:cadimos/livepraise.git`

Após isso, execute a instalação pelo npm: 
`npm install`

e por último, compilar o Sqlite3: 
`npm run rebuild`

Depois de todos os passos executados, basta iniciar a aplicação: 
`npm start`

Sempre que o modulo do electron é atualizado para uma versão superior, é necessario executar novamente o comando de compilação do Sqlite3: 
`npm run rebuild`