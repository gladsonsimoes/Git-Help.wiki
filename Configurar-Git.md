****Configuração do git****

### Ver configurações do git:

listar todas as configurações
~~~
git config --list
~~~

listar configuração global
~~~
git config --list --global
~~~

### Adicionar conta do github no git:

****Username****
~~~
git config -–global user.name youruserNameGithub
~~~
No campo <b> youruserNameGithub </b> troque pelo seu username da sua conta do github 

****Email:****
~~~
git config -–global user.email youremail@email.com
~~~

no campo <b> youremail@email.com </b> coloque seu email que será utilizado para os commits <br><br>
<b> ATENÇÃO sobre o EMAIL: </b> na parte de configuração de email: https://github.com/settings/emails <b> desmarque </b> a opção <b> Keep my email addresses private </b> com ele marcado os commits não serão efetuado com sucesso!

---

## Remover conta git:

para remover:
~~~
git config --global --unset user.name
git config --global --unset user.email
~~~
