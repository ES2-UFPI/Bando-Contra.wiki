# PREPARAÇÃO PARA INSTALAÇÃO DO AMBIENTE DE DESENVOLVIMENTO

Neste tutorial, você irá aprender como configurar o ambiente de desenvolvimento em Django. Para fazer isso, ao longo do tutorial você receberá instruções de como instalar diversos programas no seu computador e configurar algumas contas online caso necessário. Esta página reúne as instruções de instalação e registro em um só lugar.

## 1. Instale o Python

Django é escrito em Python. Precisamos de Python para fazer qualquer coisa no Django. Vamos começar por instalá-lo! Queremos que você instale a versão mais recente do Python 3, então, se você tiver uma versão anterior, precisará atualizá-la.

<h3>Windows</h3>

Você pode baixar Python para Windows do site https://www.python.org/downloads/windows/. Clique no link "Versão mais recente do Python 3 - Python x.x.x". Se o seu computador está executando uma versão 64-bit do Windows, baixe o instalador executável Windows x86-64. Caso contrário, baixe o instalador executável Windows x86. Depois de baixar o instalador, você deve executá-lo (com clique duplo) e seguir as instruções fornecidas.
Uma coisa para prestar atenção: durante a instalação, você notará uma janela marcada "Setup". Certifique-se de marcar a caixa "Adicionar Python 3.6 ao PATH" ou "Adicionar Python às suas variáveis de ambiente" e clicar em "Instalar Agora", como mostrado aqui (pode aparecer um pouco diferente se você estiver instalando uma outra versão):

![Imagem do instalador Python](https://i.ibb.co/XscYM7v/python-installation-options.png)

<h3>Mac OS X</h3>

Observação: Antes de instalar o Python no Mac OS X, você deve garantir que suas configurações permitem a instalação de pacotes que não estejam na App Store. Vá para as preferências do sistema (dentro da pasta Aplicativos), clique em "Segurança & Privacidade" e depois na guia "Geral". Se a configuração "Permitir que apps baixados:" estiver definida como "Mac App Store," mude para "Mac App Store e desenvolvedores identificados."

Você precisa visitar <https://www.python.org/downloads/release/python-361/> e baixar o instalador do Python:
- Faça o download do arquivo Mac OS X 64-bit/32-bit installer,
- Dê um duplo clique no arquivo python-3.6.1-macosx10.6.pkg para executar o instalador.


<h3>Linux</h3>

Digite o seguinte comando no terminal: `sudo apt install python3`


## 2. Instale um editor de código

Existem muitos editores de código diferentes e escolher um trata-se essencialmente de preferência pessoal. A maioria dos programadores de Python usa os complexos, mas extremamente poderosos IDEs (Integrated Development Environments, ou, em português, Ambientes de Desenvolvimento Integrado), tais como o virtual studio code.

<h3>Visual Studio Code</h3>

O Visual Studio Code é um editor de código desenvolvido pela Microsoft para Windows, Linux e macOS. Inclui suporte para depuração, controle Git incorporado, destaque de sintaxe, conclusão de código inteligente, snippets e reação de código. 

Link para download: <https://code.visualstudio.com/download>

A partir do link pode-se escolher de acordo com o sistema operacional utilizado. Usuários do windows devem atentar para a versão (64 ou 32 bits).

## 3. Configure o ambiente virtual

Antes de instalar o Django, vamos instalar uma ferramenta muito útil para ajudar a manter o ambiente de trabalho no nosso computador organizado. Você pode pular esse passo, mas ele é altamente recomendado. Começar com a melhor instalação possível poupará você de muito trabalho no futuro!
Vamos criar um ambiente virtual (também chamado um virtualenv). O virtualenv isolará seu código Python/Django em um ambiente organizado por projetos. Isso significa que as alterações que você fizer em um website não afetarão os outros projetos que você estiver desenvolvendo ao mesmo tempo.

1. Instale o virtualenv com o seguinte comando `pip install virtualenv`
2. Para criar a virtualenv usa a seguinte sintaxe:

~~~Linux e Mac OS
python3 -m venv nome_de_sua_escolha. para Linux ou MAC OS
~~~
~~~Windows
python -m venv nome_de_sua_escolha. Para Windows
~~~

3. Para Iniciar vá no diretório que está a pasta com o nome que você escolheu para o seu ambiente virtual:

- Se for no linux ou Mac os faça:  nome_do_seu_ambiente/bin/activate
- Se for no windows faça : nome_do_seu_ambiente/Scripts/activate

4. Para desativar o ambiente virtual é só digitar deactivate

## 4. Instale o Django

Agora que você tem seu virtualenv ativo, pode instalar o Django com o seguinte comando `pip install Django`.

## 5. Instale o Git

Para instalar o git, siga os passos da página oficial do projeto <https://git-scm.com/book/pt-br/v2/Come%C3%A7ando-Instalando-o-Git>



# EXEMPLO BÁSICO

## 1. Inicie o projeto Django

para iniciar um projeto Django vamos digitar o seguinte comando no terminal `django-admin startproject mysite .`. O ponto . é crucial por que ele diz para o script instalar o Django no diretório atual (o ponto . é um atalho para referenciar este diretório).

## 2. Criei um aplicação

Para criar uma aplicação no Django usamos o seguinte comando: `python manage.py startapp nomeDoAplicativo` ou `python3 manage.py startapp nomeDoAplicativo` para quem está no linux. Após você rodar o comando anterior, um diretório foi criado com vários arquivos dentro, esses arquivos são essenciais para que nossa aplicação funcione, esses arquivos são os models, Views e outras.

## 3. URLs

No arquivo URLs dentro do App que criamos, definimos a url das páginas que vamos criar, para fim de exemplo vamos colocar apenas uma url, que será da página inicial.

`path(‘index/’, views.index, name=”index”)`

Esse trecho de código acima e uma função que recebe três parâmetros, primeiro a definição da URL, depois temos a função que é importada da Views e por fim o nome da URL, esse ultimo parâmetros é opcional.

## 4. Views

No arquivo Views vamos criar a função index, nessa função vai ficar a lógica da página, para fins de exemplo vamos apenas definir a função e retornar um Hello World.


~~~python
from django.shortcuts import render

def index(request):
	
	context = { title: “Hello World” }
	return render(request, ‘nomeDoApp/template.html’, context)
~~~


## 5. Templates

Para criar um template (Página HTML), primeiro crie o diretório, Dentro do aplicativo que criamos, vamos criar uma pasta com o nome templates, depois vamos criar uma pasta com o nome do aplicativo e dentro desta pasta criamos os templates.

# EXEMPLO DE PERSISTÊNCIA
A seguir o processo de criação de um exemplo simples de persistência, os passos mostram como armazenar uma lista de compras e visualizá-la em uma página HTML.

## 1. Models
No arquivo `models.py` definimos todos os objetos chamados Modelos, este é um lugar em que vamos definir a lista de compras.
~~~python
from django.db import models

class Compra(models.Model):
    item = models.CharField(
        'item',
        default=None,
        max_length=255,
        null=False,
        blank=False
    )
~~~
Todo modelo criado em `models.py` deve ser registrado em `admin.py` da seguinte forma:
~~~python
from django.contrib import admin

from .models import Compra

admin.site.register(Compra)
~~~
Ao final de alterações em modelos, deve-se executar `python manage.py makemigrations` seguido de `python manage.py migrate`, obrigatoriamente nessa ordem.
## 2. Forms
Para cadastrar e editar modelos, o django disponibiliza a classe ModelForm para criar formulários a partir de modelos. Em nosso exemplo, foi feito da seguinte forma no arquivo `forms.py`:
~~~python
from django import forms
from django.forms import ModelForm

from .models import Compra

class CompraForm(ModelForm):
    class Meta:
        model = Compra
        fields = {'item'}
~~~
## 3. Views e Templates
Para o exemplo escolhido, há 3 páginas que interagem com o formulário e modelo, cada uma tem uma view própria.

Antes de declarar as views, é necessário importar alguns módulos que serão utilizados, além do formulário e do modelo. No início de `views.py` tem:
~~~python
from django.shortcuts import render, redirect, get_object_or_404

from .models import Compra
from .forms import CompraForm
~~~

### Listar
A primeira página apenas lista todos os itens cadastrados. 

A view acessa o banco de dados para obter os itens da lista e retorna ao cliente o template.

~~~python
def listar(request):
    lista = Compra.objects.all()
    return render(request, 'core/listar.html', {'lista': lista})
~~~
Dado a lista como contexto, através da linguagem de template do Django é possível acessar os itens da seguinte forma:
~~~html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cadastrar</title>
</head>
<body>
    <h1>Compras</h1>
    <br>
    <ul>
        {% for compra in lista %}
            <li>{{ compra.item }} <a href="{% url 'editar' compra.id %}">editar</a></li>
        {% endfor %}
    </ul>
    <a href="{% url 'cadastrar' %}">Cadastrar</a>
</body>
</html>
~~~
Links para as outras páginas foram adicionas nesse template seguindo os seguintes padrões especificados em `urls.py`:
~~~python
urlpatterns = [
    path('admin/', admin.site.urls),
    path('', views.index, name='index'),
    path('listar/', views.listar, name='listar'),
    path('cadastrar/', views.cadastrar, name='cadastrar'),
    path('editar/<int:pk>/', views.editar, name='editar')
]
~~~
### Cadastrar
Outra página é responsável por utilizar o `ModelForm` criado para cadastrar um novo item.

Nesse caso, a requisição pode ser um método GET ou POST caso o cliente esteja solicitando o template ou enviando dados do formulário, respectivamente. Há um desvio condicional para tratar cada caso. Quando o cliente enviar os dados do formulário, ainda é necessário verificar se eles são válidos. Após a validação, tudo é salvo no banco de dados e o cliente é redirecionado para página de lista de itens. Tudo isso é implementado da seguinte forma:
~~~python
def cadastrar(request):
    if request.method == "POST":
        form = CompraForm(request.POST)
        if form.is_valid():
            form.save()
            return redirect('listar')
    else:
        form = CompraForm()
    return render(request, 'core/cadastrar.html', {'form': form})
~~~
No arquivo html, `{% csrf_token %}` e `{{ form.as_p }}` são utilizados dentro da tag form a visulização dos campos do formulário, como exposto a seguir:
~~~html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cadastrar</title>
</head>
<body>
    <h1>Cadastrar comprar</h1>
    <form method="POST">
        {% csrf_token %}
        {{ form.as_p }}
        <button type="submit" class="save btn btn-default">Save</button>
    </form>
</body>
</html>
~~~
### Editar
Por último, há uma página para edição de um item da lista de compras. É semelhante a página de cadastro, porém a instância do modelo deve ser passado como parâmetro na criação do `ModelForm`. Além disso, é utilizado o mesmo template de cadastro.
~~~python
def editar(request, pk):
    compra = get_object_or_404(Compra,id=pk)
    if request.method == "POST":
        form = CompraForm(request.POST, instance=compra)
        if form.is_valid():
            form.save()
            return redirect('listar')
    else:
        form = CompraForm(instance=compra)
    return render(request, 'core/cadastrar.html', {'form': form})
~~~

# BOOTSTRAP

## 1. CSS
Copie e cole esse estilo no `<head>` do html antes de qualquer outro estilo para carregar o css:

~~~html
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.0.0/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-wEmeIV1mKuiNpC+IOBjI7aAzPcEZeedi5yW5f2yOq55WWLwNGmvvx4Um1vskeMj0" crossorigin="anonymous">
~~~

## 2. JS

~~~html
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.0.0/dist/js/bootstrap.bundle.min.js" integrity="sha384-p34f1UUtsS3wqzfto5wAAmdvj+osOnFyQFpp4Ua3gs/ZVWx6oOypYoCJhGGScy+8" crossorigin="anonymous"></script>
~~~

## 3. Exemplo

~~~html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">

    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.0.0/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-wEmeIV1mKuiNpC+IOBjI7aAzPcEZeedi5yW5f2yOq55WWLwNGmvvx4Um1vskeMj0" crossorigin="anonymous">

    <title>Hello, world!</title>
  </head>
  <body>
    <div class="container">
        <div class="card">
            <div class="card-header">
              Bootstrap Card
            </div>
            <div class="card-body">
              <h5 class="card-title">Hello, world!</h5>
              <p class="card-text">My first bootstrap</p>
            </div>
        </div>
    </div>
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.0.0/dist/js/bootstrap.bundle.min.js" integrity="sha384-p34f1UUtsS3wqzfto5wAAmdvj+osOnFyQFpp4Ua3gs/ZVWx6oOypYoCJhGGScy+8" crossorigin="anonymous"></script>
  </body>
</html>
~~~

# Crispy-forms
Django crispy forms possibilita estilos nos formulários produzidos pela linguagem de template do django. Deve usar o seguinte comando para instalação no ambiente virtual usando o pip:

`pip install django-crispy-forms`

Após em instalado deve-se incluir crispy_forms em INSTALLED_APPS em settings.py:

~~~python
INSTALLED_APPS = (

    ...

    'crispy_forms',

)
~~~

Para utilizar formulários crispy, deve incluir `{% crispy %}` no início do template e utilizar o filtro `|crispy`  nos formulários (Ex: `{{ form|crispy }}`) ou o filtro `|as_crispy_field` em um campo do formulário (Ex: `{{ field|as_crispy_field }}`).

# Tutoriais em vídeo
[Preparação para instalação do Ambiente de Desenvolvimento](https://drive.google.com/file/d/1Vpd842U8xp7gGsE67GOX1KQ08kSLaVIm/view?usp=sharing)<br>
[Exemplo Básico](https://drive.google.com/file/d/1-8YWS8ziDgmcKpQh93oMZZjYaShdmatD/view)<br>
[Exemplo de Persistência](https://drive.google.com/file/d/1kCa-YL_NsmHTQrwJvfN7HUlcjUJq7WDn/view?usp=sharing)<br>
[Exemplo de Bootstrap e Crispy-forms](https://drive.google.com/file/d/1nfKNNbdUsr6RMCrRU91F7zBXxarfDPIh/view?usp=sharing)<br>