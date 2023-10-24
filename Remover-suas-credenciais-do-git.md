Comando para remover suas credenciais 

~~~
git config --global --unset credential.helper
~~~

caso de erro verifique se há somente um `helper`:

- acesse o editor do terminal
~~~
git config --global --edit
~~~

- verifique se há somente um helper desse jeito
~~~gitconfig
[credential]
    helper = manager
~~~
