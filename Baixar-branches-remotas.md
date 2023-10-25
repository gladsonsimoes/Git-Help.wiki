### Mesclagem remota de uma branch desejada do jeito rápido

selecionar a branch main
~~~
git checkout main
~~~

pegar os dados da branch e alterar do main
~~~
git pull origin <branch>
~~~

lancar remotamente:
~~~
git push
~~~

### outra forma tbm:

~~~
git checkout main
git merge <branch>
git push
~~~