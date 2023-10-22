Passo a passo de enviar seu Projeto para o github

1 - Criar o repositório remoto no github para guardar seu projeto ( quando for criar não adicione o README e o .gitignore )

2 - Configure sua conta do github no git 

3 - Abra o terminal e selecione o diretório raiz do seu projeto em seu dispositivo e inicialize como repositório git com o comando `git init`

4 - copie a url do repositório criado no github e cole depois do comando `git remote` , como no exemplo:
~~~
git remote https://github.com/userName/repository
~~~

5 - crie a branch main:
~~~
git branch -M main
~~~

6 - adicione todos os arquivos do seu projeto:
~~~
git add .
~~~

7 - confirme os arquivos adicionados 
~~~
git commit -m "first commit"
~~~

8 - Envie a confirmação dos arquivos para o github:
~~~
git push -u origin main
~~~

9 - Caso não tenha autenticação Coloque seu username e sua senha <b> (a senha tem que ser o token Criado no github ) </b>