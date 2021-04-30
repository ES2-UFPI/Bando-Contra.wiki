![aaaa](https://i.imgur.com/EFm96Mn.jpg)

Será utilizado a arquitetura MTV (Model, Template e View), semelhante à arquitetura MVC (Model, View, Controller). O framework de desenvolvimento web chamado Django implementa essa arquitetura em sua estrutura, ele será aplicado neste projeto em conjunto com a linguagem de programação Python.

##  Model
Esta camada possui a responsabilidade de mapear o banco de dados para o projeto. É equivalente à camada Model da arquitetura MVC.
## Template
Esta camada possui a responsabilidade de exibir as informações para o usuário da aplicação, neste caso utilizando páginas HTML renderizadas nos navegadores. É equivalente a camada View da arquitetura MVC. Para proporcionar a melhor experiência ao usuário será utilizado o Bootstrap para desenvolver os componentes da interface e front-end para a aplicação web usando CSS e Javascript.
## View
Esta camada determina a lógica da aplicação. Possui responsabilidades semelhantes a camada Controller da arquitetura, porém há diferenças conceituais entre elas. Segundo os desenvolvedores do framework Django, na arquitetura MTV, a view define apenas quais dados serão exibidos para o usuário, como são exibidos é de responsabilidade do Template e o próprio framework implementa as obrigações respectivas ao Controller.

# Detalhamento dos Módulos

## Lado do cliente
### Página web
Documento escrito na linguagem HTML que é renderizado por um navegador.
## Lado do Servidor
### Url
Conjunto de padrões que definem as rotas (caminhos), para acessar a aplicação é suas respectivas páginas. Esse módulo mapeia padrões URL à views específicas.
### View
Camada responsável por processar as requisições provenientes dos usuários, formar uma resposta e enviá-la aos usuários.
### Model
Camada responsável por mapear e manipular o banco de dados. Ele contém os campos e comportamentos essenciais dos dados que você está gravando.
### Banco de dados
A aplicação utilizará o Banco de Dados SQLite, instalado localmente. Este módulo possui baixa complexidade, apenas fornecendo um serviço de persistência de Dados a serem utilizados (lidos e escritos), pelo servidor WEB.

# Padrões de Projetos Utilizados

## Facade 
É uma classe que fornece uma interface simples para um subsistema complexo que contém muitas partes que se movem. Uma fachada pode fornecer funcionalidades limitadas em comparação a  trabalhar com os subsistemas diretamente, também é um objeto que provê uma interface simplificada para um corpo de código maior, como por exemplo, uma biblioteca de classes. Contudo, ela inclui apenas aquelas funcionalidades que o cliente se importa. A ideia de implementação desse padrão, é garantir que ao implementar funcionalidades mais complexas, promovendo um fraco acoplamento entre os subsistemas e seus clientes.

## Factory
O Factory Method é um padrão criacional de projeto que fornece uma interface para criar objetos em uma superclasse, mas permite que as subclasses alterem o tipo de objetos que serão criados . Factory Method é utilizado para criar objetos assim como o Template Method é usado para criar algoritmos. Uma superclasse específica todos os padrões e comportamentos genéricos, e depois delega os detalhes da criação para as subclasses que são fornecidas pelo cliente. O Factory Method faz um design mais customizável e somente um pouco mais complicado. Outros design patterns requerem novas classes, enquanto que o Factory Method precisa somente de uma no operação. As pessoas regularmente utilizam o Factory Method como o padrão de criar objetos

# Diagrama de Implantação

![](https://i.imgur.com/MaULzpo.png)

# Definição Tecnológica

A escolha da aplicação web foi feita devido a facilidade de disseminação entre os clientes e futuros parceiros. Além do mais, temos a portabilidade em acessar o sistema de diferentes locais e diferentes dispositivos, sem a necessidade de instalação de nenhum sistema adicional.
Além de ser uma linguagem simples de utilizar e entender, Python possui uma grande comunidade e, por consequência, possui muito material de estudo. Já Django é o framework para desenvolvimento de aplicações web mais popular dessa linguagem, além de ser bem sedimentado e robusto. Esses motivos contribuem bastante para utilização dessas ferramentas.
A utilização de estilos pré-prontos fornecidos pelo Bootstrap diminui o trabalho empregado na implementação, por isso foi decidido utilizá-lo. Afinal as funcionalidades fornecidas por ele são bastante recomendadas e foram cuidadosamente implementadas ao longo dos anos. Não havia motivos para tentar recriá-las.
Para persistência de dados, será utilizado um banco de dados relacional. A ampla utilização do modelo relacional em projetos de banco de dados, a extensa bibliografia relacionada e a disponibilidade de ferramentas de uso gratuito e código aberto motivou a escolha. O banco de dados padrão do Django é SQLite, um modelo relacional.
