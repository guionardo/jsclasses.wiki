Utilização:
dialogOptions(options,disabled);

`options = [{name:"descat",label:"Descrição",type:"text",placeholder:"Descrição da coisa",
options:[{v:0,n:"Opção 0"},{v:2,n:"Opção 2"}]}];`

`disabled` é opcional e caso for informado `true`, os inputs/selects terão o atributo `disabled` e não serão editáveis.

Propriedades de options:

* name nome e id do input/select
* label descrição/etiqueta
* type tipo: text|number|date|select
* placeholder descrição interna do input
* value: valor do input/select
* options: array com opções do select 

