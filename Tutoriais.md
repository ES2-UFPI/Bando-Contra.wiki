# PREPARAÇÃO PARA INSTALAÇÃO DO AMBIENTE DE DESENVOLVIMENTO

## 1. Instale o Python
## 2. Instale um editor de código
## 3. Configure o ambiente virtual
## 4. Instale o Django
## 5. Instale o Git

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


```
def index(request):
	
	context = { title: “Hello World” }
	return render(request, ‘nomeDoApp/template.html’, context)
```


## 5. Templates

Para criar um template (Página HTML), primeiro crie o diretório, Dentro do aplicativo que criamos, vamos criar uma pasta com o nome templates, depois vamos criar uma pasta com o nome do aplicativo e dentro desta pasta criamos os templates.

No vídeo abaixo é explicado com mais cada uma desses arquivos e como faz para poder iniciar uma aplicação.

[Tutorial Video](https://drive.google.com/file/d/1-8YWS8ziDgmcKpQh93oMZZjYaShdmatD/view)

[Tutorial Video](https://drive.google.com/file/d/1-8YWS8ziDgmcKpQh93oMZZjYaShdmatD/view)

# EXEMPLO DE PERSISTÊNCIA

## 1. Models
No arquivo `blog/models.py` definimos todos os objetos chamados Modelos, este é um lugar em que vamos definir a lista de compras.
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
Todo modelo criado em `models.py` deve ser registrado em `admin.py` da seguinte forma
~~~python
from django.contrib import admin

from .models import Compra

admin.site.register(Compra)
~~~
## 2. Forms

~~~python
from django import forms
from django.forms import ModelForm

from .models import Compra

class CompraForm(ModelForm):
    class Meta:
        model = Compra
        fields = {'item'}
~~~
## 3. Views

### Listar

~~~python
def listar(request):
    lista = Compra.objects.all()
    return render(request, 'core/listar.html', {'lista': lista})
~~~
### Cadastrar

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
### Editar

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
## 4. Templates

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