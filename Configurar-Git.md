### Adicionar conta do github no git:

****1. adicione seu Username do github****
~~~
git config --global user.name youruserNameGithub
~~~
-  No campo <b> youruserNameGithub </b> troque pelo seu username da sua conta do github 
---
****2. Adicione seu Email do github**** 
~~~
git config --global user.email youremail@email.com
~~~
- no campo <b> youremail@email.com </b> coloque seu email que será utilizado para os commits
- <b> ATENÇÃO sobre o EMAIL: </b> na parte de configuração de email: https://github.com/settings/emails <b> desmarque </b> a opção <b> Keep my email addresses private </b> com ele marcado os commits não serão efetuado com sucesso!
---
****3. Verifique se foi colocado corretamente**** 
~~~
git config --list --global
~~~
- user.name deve estar com o seu username do github
- user.email deve estar com o email que está no github para receber os commits
---
****4. Salvar credential caso peça username e senha**** 

quando for realizar seu `git push` ou `git clone` irá pedir seu username e senha ( a senha é um token que tem que ser criado no github ), para que possa ser salvo e não ficar pedindo toda hora seu <b> userName </b> e sua senha você pode fazer assim: 

Salvar de forma permanente (recomendável para seu computador pessoal, mesmo removendo essa configuração pode ser que ainda salve sua conta , caso tenha usado com o token é só gerar um novo código de token ou remover)
~~~
git config --global credential.helper store
~~~

ou

Salvar de forma temporária (recomendável para salvar temporariamente)
~~~
git config --global credential.helper 'cache --timeout=600'
~~~
Obs: esse comando acima salva em 600 segundos ou seja a credencial será salva em 10min para pedir outra autenticação novamente
