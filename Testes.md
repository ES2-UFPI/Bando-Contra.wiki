À medida que websites crescem, eles se tornam mais difíceis de testar manualmente. Não apenas mais para testar, mas, as interações entre componentes tornam-se mais complexas, uma pequena mudança em uma área pode impactar outras áreas, portanto mais mudanças serão necessárias para garantir que tudo permaneça funcionando e erros não sejam introduzidos à medida que mais alterações forem feitas. Uma maneira de mitigar esses problemas é escrever testes automatizados, que podem ser executados facilmente e confiavelmente toda vez que você faz uma alteração. Este tutorial mostra como automatizar testes unitários para esse projeto de website utilizando o framework de testes do Django. Django fornece um framework de teste com uma baixa hierarquia de classes construida na biblioteca padrão unittest de Python. Apesar do nome, este framework de teste é adequado para testes unitários e de integração. O framework Django adiciona métodos e ferramentas de API para ajudar a testar o comportamento web e específico do Django.

## Testes em Django - passo a passo.

1. Primeiro criamos uma pasta com o nome de test dentro do aplicativo na qual deseja testar suas funcionalidades.
2. Dentro dessa pasta deve ser criada o arquivo __init__.py para poder informar para Django que essa pasta e um módulo.
3. Dentro da pasta test deve ser criado os arquivos .py onde vai está a implementação dos testes.
4. Após implementar os testes use o comando abaixo para rodar os testes.

~~~Windows
python manage.py test caminho.para.arquivo
~~~
~~~Linux ou MacOs
python3 manage.py test caminho.para.arquivo
~~~

[Clique aqui para ver o tutorial caso tenha alguma dúvida](https://drive.google.com/file/d/1w_8rrdXwnRCB--AgEJXw4eFhB98a6ptU/view?usp=sharing)
