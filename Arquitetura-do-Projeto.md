

## Componentes de aplicativo
### Activity (atividade)
Uma `Activity` é basicamente uma classe gerenciadora de UI (Interface com o usuário). Todo aplicativo Android começa por uma `Activity`. Todas as `activities` são independentes entre si, embora um conjunto de `activities` possam funcionar juntas para oferecer uma experiência coesa ao usuário. Isso também quer dizer que uma `activity` pode iniciar outra em outra aplicação caso tenha permissão.



## Padrão de Arquitetura MVC - Model View Controller
O padrão de arquitetura MVC separa a aplicação em três partes: **Model, View e Controller**. Isto força a separação de responsabilidades, fazendo com que a camada de manipulação de dados (**model**) e a camada de controle (**controller**) sejam desacopladas da camada de interação com o usuário (**view**). Como resultado espera-se que o código da aplicação seja mais fácil de testar e manter.

### Model
A camada _Model_ representa um conjunto de classes que descrevem as regras de negócio, bem como as operações de acesso a dados, ou seja, o modelo de dados. Ele também define regras acesso para os dados, isto significa que é no model que é definido como os dados podem ser alterados e manipulados.

### View

A camada _View_ representa os componentes da interface do usuário. Tudo o que se faz nesta camada é a responsabilidade de exibir os dados recebidos do controlador como resultado. Aqui são definido os _design_ das `activities`, assim como todos os `resources`(cores, _strings_, estilos, ícones, etc ) que serão utilizados na aplicação. Os elementos de interface chamados _widgets_ (_EditText, TextView, ListView,_ etc.) também fazem parte desta camada.

### Controller

O controlador é responsável ininicializar e povoar os elementos da _View_. É nesta camada que são processados as requisições. Recebe a entrada dos usuários através da _View_, depois processa os dados do usuário com a ajuda do _Model_ e passa os resultados para a _View_. Normalmente, ele atua como um intermediador entre a _View_ e o _Model_. 

![Diagrama da Arquitetura MVC](https://github.com/dariofrazao/projetopetemfoco/blob/master/Android%20MVC%20Diagram.jpg)

## Implementação no Android

Uma abordagem de uso desde modelo no android é usar classes `activitys` como classes _Controller_ e os arquivos `resource` como a camada View.
