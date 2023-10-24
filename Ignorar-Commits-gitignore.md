Sabe aquele arquivo que não deve ser enviado para o github por exemplo uma imagem de teste , ou arquivos de configurações pessoal e você precisa ignorá-lo para que o projeto não fique com arquivos obsoleto,então a gente utiliza um arquivo chamado `.gitignore`

1 - Criar arquivo gitignore 
crie um arquivo chamado `.gitignore` no diretório em que deseja ignorar as alterações futuras.

2 - Dentro do arquivo `.gitignore` colocar comando para ignorar , exemplos: 

~~~gitignore
## ignorar um diretório:
pasta/

## ignorar um diretório oculto:
.pasta/

## ignorar arquivos futuros dentro do diretório:
pasta/*

## ignorar os arquivos com o tipo de extensão (definir qual formato dos arquivos que será ignorado):
.html
~~~

3 - Limpar cache
atualizar a definição feita no gitignore caso o arquivo exista:

arquivo:
~~~
git rm -r --cached arquive
~~~

diretório:
~~~
git rm -r --cached directory/
~~~

acessar o diretório e o arquivo:
~~~
git rm -r --cached directory/arquive
~~~

