# O QUE É JSON? 
> > ### _É uma forma de armazenamento de dados (transporte de dados)._

geralmente usado quandos os dados de um Servidor vão para a página.
***

 * JSON significa Java Script Object N otation _ _
*  JSON é um formato leve de intercâmbio de dados
*  JSON é independente de linguagem 
*  JSON é "autodescritivo" e fácil de entender

A sintaxe JSON é derivada da sintaxe de notação de objeto JavaScript, mas o formato JSON é apenas texto. O código para leitura e geração de dados JSON pode ser escrito em qualquer linguagem de programação.

***
## Exemplo de JSON 

_{_
_"Funcionários":[_
  _{"Nome":"João", "Sobrenome":"Henrique"},_
  _{"Nome":"Anna", "Sobrenome":"Smith"},_
  _{"Nome":"Paulo", "Sobrenome":"Sergio"}_
_]_
_}_

***
### Fazendo uma analise sintática podemos dizer que JSON é sintanticamente similar ao código para criar objetos em javascript.
### devido a isso podemos converter um objeto em javascript em JSON.

***
# Regras de sintaxe JSON

* Os dados estão em pares nome/valor
* Os dados são separados por vírgulas
* Chaves seguram objetos
* Os colchetes contêm matrizes

Dados JSON
 dados(nome) e dados(valor) ==> dados(nome)="NOME" e dados(valor)="SOBRENOME"
_{"Nome":"José", "Sobrenome": "Oliveira"}_

***
# Matriz JSON
As matrizes JSON são escritas entre colchetes.
Assim como em JavaScript, um array pode conter objetos:

_"Funcionarios":[_
_{"Nome":"Roberto", "Sobrenome": "Silva"},_
_{"Nome":"Maria", "Sobrenome": "Izabel"},_
_{"Nome":"Joana", "Sobrenome": "Mabel"}_
_]_

No exemplo acima, o objeto "funcionários" é um array. Ele contém três objetos.

Cada objeto é um registro de uma pessoa (com um nome e um sobrenome).

***
# Convertendo um texto JSON em um objeto JavaScript

Let TextoRo =  '{ "Funcionarios" : [' +
'{ "nome":"marcos" , "sobrenome":"silva" },' +
'{ "nome":"beto" , "sobrenome":"lima" },' +
'{ "nome":"maria" , "sobrenome":"pereira" } ]}';

para converter vamos utilizar um a função interna do Javascript **_JSON.parse()_** que converte uma string em um objeto (javascript)


**_const obj = JSON.parse(TextoRo);_**
 
segue o modelo de uma home page 

![image](https://github.com/rodrigorooliveira/Ferramentas-uteis/assets/68756450/54a1ceaf-f50f-4f36-9cd3-499ae6af6e16)
