### Remover todas as configurações do git do computador via terminal git:
~~~
git config --unset --global user.name
git config --unset --global user.email
git config --unset --global credential.helper
git config --unset --global credential.credentialStore 
git config --unset --global safe.directory
~~~
---
### Remover uma configuração em especifico
Os comandos acima removem <b> todas </b> configurações globais mais usadas , mas se caso queira remover separadamente você pode usar os comandos de forma separada:

Remover username
~~~
git config --unset --global user.name
~~~

Remover email de commits
~~~
git config --unset --global user.email
~~~

Remover salvamento de credencial (mesmo removendo essa configuração pode ser que ainda salve sua conta , caso tenha usado com o token é só gerar um novo código de token ou remover)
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
### Remover configurações no arquivo de configuração do git `.gitconfig`

1. acesse o arquivo `.gitconfig`
2. remova as configurações que pretende remover