# Introdução

***
O nodemon é uma biblioteca que ajuda no desenvolvimento de sistemas com o Node.js reiniciando automaticamente o servidor.

Imagine a seguinte situação, você está desenvolvendo uma aplicação com o Node, e criou uma rota, para acessá-la, é preciso reiniciar o servidor.

Caso crie um controller, ou algum outro método para se conectar com essa rota, será necessário reiniciar novamente para que seja aplicado as alterações.

Veja que a cada alteração, é necessário reiniciar o servidor, para que a mudança seja realmente aplicada, e fazer isso durante um dia inteiro de desenvolvimento é bem desgastante.

É exatamente esse problema que o Nodemon resolve, ele fica monitorando a aplicação em Node, e assim que houver qualquer mudança no código, o servidor é reiniciado automaticamente.

Com isso é possível ganhar muito mais produtividade durante o desenvolvimento.

***
# Instalação
<html>
<body>
<!--StartFragment--><p style="box-sizing: border-box; margin: 0px 0px 30px; padding: 0px; color: rgb(39, 38, 38); font-family: Arial, Helvetica, sans-serif, Arial, Helvetica, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Há basicamente duas formas de instalação, e você pode escolher qual desejar.</p><p style="box-sizing: border-box; margin: 0px 0px 30px; padding: 0px; color: rgb(39, 38, 38); font-family: Arial, Helvetica, sans-serif, Arial, Helvetica, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">A primeira forma, é utilizada para caso você queira acessar o nodemon em qualquer diretório do seu sistema operacional, com isso, qualquer diretório que tenha uma aplicação Node, poderá ser iniciada com ele.</p><div class="wp-block-syntaxhighlighter-code " style="box-sizing: border-box; color: rgb(39, 38, 38); font-family: Arial, Helvetica, sans-serif, Arial, Helvetica, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div style="box-sizing: border-box;"><div id="highlighter_101734" class="syntaxhighlighter  plain" style="box-sizing: border-box; width: 789px; margin: 1em 0px !important; position: relative !important; overflow: auto hidden !important; font-size: 1em !important; padding: 0.5em 1em !important; background-color: white !important;">

1 | npm install -g nodemon
-- | --


</div></div></div><p style="box-sizing: border-box; margin: 0px 0px 30px; padding: 0px; color: rgb(39, 38, 38); font-family: Arial, Helvetica, sans-serif, Arial, Helvetica, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Com essa instalação, ele ficará no projeto na parte de<span> </span><code style="box-sizing: border-box; background: rgb(208, 239, 251); border-radius: 5px; border: 1px solid var(--nv-light-bg); padding: 0px 3px; color: rgb(51, 51, 51);">devDependencies</code>.</p><p style="box-sizing: border-box; margin: 0px 0px 30px; padding: 0px; color: rgb(39, 38, 38); font-family: Arial, Helvetica, sans-serif, Arial, Helvetica, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">As duas formas são boas para ser utilizadas, e você poderá escolher a que preferir.</p><!--EndFragment-->
</body>
</html>

# Como utilizar

Para o exemplo, vou usar uma aplicação Node com o Express, e que tenha uma rota. Esse é o código:

![image](https://github.com/rodrigorooliveira/Ferramentas-uteis/assets/68756450/193f7d87-38ef-4a9c-a21e-3565d3bc3d1c)

<html>
<body>
<!--StartFragment--><p style="box-sizing: border-box; margin: 0px 0px 30px; padding: 0px; color: rgb(39, 38, 38); font-family: Arial, Helvetica, sans-serif, Arial, Helvetica, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Caso você tenha optado pela primeira instalação, para iniciar essa aplicação, é possível navegar até o diretório da aplicação pelo terminal e digitar o seguinte comando:</p><div class="wp-block-syntaxhighlighter-code " style="box-sizing: border-box; color: rgb(39, 38, 38); font-family: Arial, Helvetica, sans-serif, Arial, Helvetica, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div style="box-sizing: border-box;"><div id="highlighter_200888" class="syntaxhighlighter  plain" style="box-sizing: border-box; width: 789px; margin: 1em 0px !important; position: relative !important; overflow: auto hidden !important; font-size: 1em !important; padding: 0.5em 1em !important; background-color: white !important;">

1 | nodemon server.js
-- | --


</div></div></div><!--EndFragment-->
</body>
</html>

A aplicação será iniciada e começará a ser monitorada, e a cada alteração, será reiniciada automaticamente, a saída no terminal será essa:
![image](https://github.com/rodrigorooliveira/Ferramentas-uteis/assets/68756450/2b981a23-50fc-4200-a2eb-7e6dac5f7eb7)

A cada alteração, ele irá reiniciar e mostrar essa mesma saída.


***

# Iniciar por script

Caso tenha optado pela segunda opção de instalação, de instalar somente nesse projeto como dependência de desenvolvimento, será necessário registrar um script no _package.json_.

No _package.json_, é possível criar um script para iniciar a aplicação, esse item é muito utilizado, pois caso a aplicação tenha que subir muitos serviços, ou um comando muito extenso, compensa criar um script para isso.

No arquivo _package.json_, há uma chave scripts, que normalmente vem assim por padrão:

![image](https://github.com/rodrigorooliveira/Ferramentas-uteis/assets/68756450/0076251a-75b2-453d-a0e8-28bf8148ea67)

Para criar um novo script de inicio da aplicação, é possível criar uma chave _start_, abaixo da chave _test_, e passar para essa chave o comando de inicialização, que nesse caso será com o nodemon.

Atualize o _package.json_ para deixar dessa forma a chave de scripts:

![image](https://github.com/rodrigorooliveira/Ferramentas-uteis/assets/68756450/711487b8-a503-4083-b693-683a8f34f698)

A saída do terminal, será similar a essa:
![image](https://github.com/rodrigorooliveira/Ferramentas-uteis/assets/68756450/b4c47ebf-5fac-4c56-aaf3-7e6ffc4d56e2)

Repare que agora, em vez de executar diretamente, mostrou acima que foi executado o script do _package.json_.

***
Arquivo de configuração

Das formas mostradas anteriormente, foi mostrado somente o padrão de reinicialização que ele irá utilizar, que é basicamente, sempre que tiver alguma alteração no projeto, o servidor irá reiniciar.

As duas formas acima, vão atender a maioria dos projetos, porém, é possível passar algumas configurações a mais para o nodemon realizar algumas tarefas de forma diferente.

Como por exemplo, é possível adicionar um delay, na reinicialização do servidor, monitorar alguns arquivos específicos, ignorar o monitoramento de arquivos e entre outras configurações.

Todas essas, é possível configurar, passando flags na frente do comando principal, porém, com muitas configurações, fica um comando extenso e difícil de entender.

É possível criar um arquivo chamado nodemon.json no projeto e colocar todas as configurações dentro dele. Veja o exemplo:

![image](https://github.com/rodrigorooliveira/Ferramentas-uteis/assets/68756450/1d821a87-5a1e-493f-9582-e554f1285175)

Neste arquivo, basicamente está dizendo que é para ignorar qualquer alteração relacionada ao git, e também no diretório node_modules, que é o diretório que fica as bibliotecas.

Também tem uma configuração de delay, que irá demorar 10 segundos para reiniciar após qualquer mudança.

Com esse arquivo de configuração, quando rodar a aplicação, seja por qualquer uma das duas formas, terá uma saída como essa no terminal:
![image](https://github.com/rodrigorooliveira/Ferramentas-uteis/assets/68756450/454c2256-d4d0-4a31-a413-41dd9120de6f)


## Canais
Para ver outros canais onde o posto conteúdo e meu Github, veja os [Links do Programando Soluções.](https://programandosolucoes.dev.br/links-uteis/)

# Conclusão
O nodemon é uma excelente ferramenta de desenvolvimento, ajuda demais a não ter que ficar reiniciando a aplicação a todo momento, que além de não ser legal, também não é produtivo.

Referências:

https://www.npmjs.com/package/nodemon

