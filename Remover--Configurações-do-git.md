### Remover configurações no arquivo de configuração do git 

1. acesse o arquivo `.gitconfig`
2. remova as configurações que pretende remover
3. salve o arquivo `ctrl + s`
---

### Remover configurações via terminal
Os comandos acima removem <b> todas </b> configurações globais mais usadas , mas se caso queira remover separadamente você pode usar os comandos de forma separada:

Remover username
~~~
git config --unset --global user.name
~~~

Remover email de commits
~~~
git config --unset --global user.email
~~~

Remover salvamento de credencial
~~~
git config --unset --global credential.helper
~~~

Remover salvamento de credencialStore 
~~~
git config --unset --global credential.credentialStore 
~~~

Remover definição de diretório seguro
~~~
git config --unset --global safe.directory
~~~

---