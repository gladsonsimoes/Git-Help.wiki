### 1 - Definir salvamento de sua credencial:

Salvar de forma permanente (recomendável para seu computador pessoal)
~~~
git config --global credential.helper store
~~~


Salvar de forma temporária (recomendável para salvar temporariamente)
~~~
git config --global credential.helper 'cache --timeout=600'
~~~
Obs: esse comando acima salva em 600 segundos ou seja a credencial será salva em 10min para pedir outra autenticação novamente

