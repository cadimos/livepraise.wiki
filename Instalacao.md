# Instalação

O processo de instalação, foi pensando em ser o mais simples possível, mesmo para desenvolvimento. Abaixo veremos como realizar a instalação em cada plataforma suportado atualmente, sendo sempre atualizado.

## Windows

Para realizar a instalação no windows, basta acessar o endereço de [Releases ](https://github.com/cadimos/livepraise/releases), e baixar a versão para windows, que termina com .exe ou [clicar aqui para baixar](https://github.com/cadimos/livepraise/releases/download/v0.0.2/Live-Praise-Setup-0.0.2.exe)

## Linux

Para realizar a instalação em várias distribuições do Linux, é possível usando o snap. Para instalar, basta acessar o site do [Snap](https://snapcraft.io/livepraise) e seguir as instruções.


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