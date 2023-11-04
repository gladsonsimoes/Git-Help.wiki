### Definir salvamento de credencial

quando for realizar seu `git push` irá pedir seu username e senha ( a senha é um token que tem que ser criado no github , <a href="https://github.com/gladsonsimoes/Git-Help/wiki/Criar-Token"> Veja como criar um token no github </a> ), para que possa ser salvo e não ficar pedindo toda hora seu <b> userName </b> e sua senha você pode fazer assim: 

Salvar de forma permanente (recomendável para seu computador pessoal)
~~~
git config --global credential.helper store
~~~

ou

Salvar de forma temporária (recomendável para salvar temporariamente)
~~~
git config --global credential.helper 'cache --timeout=600'
~~~
Obs: esse comando acima salva em 600 segundos ou seja a credencial será salva em 10min para pedir outra autenticação novamente
