Nesta página veremos como enviar seu projeto local que você tem para o github, mas para isso dar certo veja os requisitos abaixo, logo depois tem a instrução.

---
Requisitos:
- Ter a ultima versão do git instalado em seu dispositivo , <a href="https://github.com/gladsonsimoes/Git-Help/wiki/Instalar-Git"> Instalação do Git </a>
- Ter adicionado sua conta git , <a href="https://github.com/gladsonsimoes/Git-Help/wiki/Adicionar-conta-no-git"> veja como adicionar sua conta no git </a>

---
### Enviando seu projeto no github:

1 - Criar o repositório remoto no github para guardar seu projeto <b> ( NÃO crie o `README.md` e `.gitignore` , se caso criou terá que ser feito o git clone) </b>


2 - Abra o terminal e selecione o diretório raiz do seu projeto em seu dispositivo e inicialize como repositório git: 
~~~
git init
~~~

3 - adicione o arquivo do seu projeto:
~~~
git add arquive
~~~
ou se for para todos os arquivos utilize: 
~~~
git add .
~~~

4 - confirme os arquivos adicionados e coloque a mensagem do commit
~~~
git commit -m "first commit"
~~~

5 - crie a branch main:
~~~
git branch -M main
~~~


6 - copie a url do repositório criado no github e cole depois do comando `git remote` , como no exemplo:
~~~
git remote add origin https://github.com/userName/repository
~~~


7 - Envie a confirmação dos arquivos para o github:
~~~
git push -u origin main
~~~

9 - na autenticação Coloque seu username e sua senha <b> (a senha tem que ser o token criado no github , <a href="https://github.com/gladsonsimoes/Git-Help/wiki/Criar-Token">como criar token no github </a>) </b>

10 - caso não tenha configurado para permanecer a autenticação <a href="https://github.com/gladsonsimoes/Git-Help/wiki/Salvar-credenciais-no-git"> veja como salvar sua credencial do git </a>

11 - pronto agora seu projeto foi salvo no github , você pode clonar do github para qualquer máquina ,  veja: <a href="https://github.com/gladsonsimoes/Git-Help/wiki/Clonar-Projeto-do-Github"> clonando seu projeto do github </a>