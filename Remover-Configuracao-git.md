Em certa situações você precisa remover sua conta do git , para remover tem duas alternativas que é removendo as configurações no arquivo de configuração do git ou via terminal, veja a seguir como remove nessas duas alternativas:

### Remover configurações no arquivo de configuração do git 

1. acesse o arquivo `.gitconfig`
2. remova as configurações que pretende remover
3. salve o arquivo `ctrl + s`
---

### Remover configurações via terminal
Comandos para remover as configurações mais usadas do git. <br>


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