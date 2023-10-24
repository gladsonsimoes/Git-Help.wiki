### Remover configurações no arquivo de configuração do git 

1. acesse o arquivo `.gitconfig`
2. remova as configurações que pretende remover
3. salve o arquivo `ctrl + s`
---

### Remover configurações via terminal
ATENÇÃO: pode acontecer de ter mais de uma configuração como o `credential.helper` nesse caso remova a configuração no arquivo `.gitconfig`
como exemplo vai ter um helper vazio que você não consegue remover:
~~~gitconfig
[credential]
    helper = 
    helper = manager
~~~

Abaixo estão os comandos para remover as configurações mais usadas do git. <br>


****Remover username****
~~~
git config --unset --global user.name
~~~

****Remover email de commits****
~~~
git config --unset --global user.email
~~~

****Remover salvamento de credencial****
~~~
git config --unset --global credential.helper
~~~

****Remover salvamento de credencialStore**** 
~~~
git config --unset --global credential.credentialStore 
~~~

****Remover definição de diretório seguro****
~~~
git config --unset --global safe.directory <diretório>
~~~

---