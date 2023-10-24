Comando para remover suas credenciais 

~~~
git config --global --unset credential.helper
~~~

<b> Em Caso de erro verifique se há somente um `helper`:</b>

### Editar no arquivo:

1.Procure pelo arquivo `.gitconfig`

2.Veja se há mais de um helper na credencial, se caso tiver mais de um remova:
~~~gitconfig
[credential]
    helper = manager
~~~

3.salve o arquivo

### Editar no terminal:
1. acesse o editor do terminal
~~~
git config --global --edit
~~~

2. verifique se há somente um helper com uma credencial
~~~gitconfig
[credential]
    helper = manager
~~~

3. Edite e salve , 
- Gravar: `^O`  = `CTRL + O`
- Confirmar : `Enter`
- Sair do editor: `^X` = `CTRL + X`
