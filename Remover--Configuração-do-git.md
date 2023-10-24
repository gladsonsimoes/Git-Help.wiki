Remover todas as configurações globais do git do computador

~~~
git config --unset --global user.name
git config --unset --global user.email
git config --unset --global credential.helper
git config --unset --global credential.credentialStore 
git config --unset --global safe.directory
~~~

Os comandos acima removem <b> todas </b> configurações globais mais usadas , mas se caso queira remover separadamente você pode usar os comandos de forma separada