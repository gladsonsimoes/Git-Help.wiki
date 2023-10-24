### 1 - Definir salvamento de sua credencial:

- Salvar de forma permanente
~~~
git config --global credential.helper store
~~~

- Salvar temporariamente:
~~~
git config --global credential.helper 'cache --timeout=600'
~~~

