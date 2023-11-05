Reverter alteração do commit:

1 - no terminal git digite:
~~~
git log --oneline
~~~
irá aparecer:

![image](https://github.com/gladsonsimoes/Git-Help/assets/99969693/e5a90931-c4e3-4c47-b5b9-e0b530f80e0f)

para sair dessa tela do terminal digite `:q`


2 - depois de ver o ultimo commit e o seu hash (código amarelo na imagem) utilize:
~~~
git revert <hash do commit>
~~~

3 - Depois irá pedir para confirmar:

No linux:  para escrever: `crtl + o`, confirmar:  `Enter` , sair da tela: `crtl + x`


<!-- Depois de reverter irá aparecer uma mensagem no console que você pode sair com o shif + q -->