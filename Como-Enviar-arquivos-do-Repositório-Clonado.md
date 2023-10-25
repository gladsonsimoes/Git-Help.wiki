## Enviando Alteração do Projeto Clonado 

****1 - Verificar se alterações do repositório clonado está de acordo com remoto****

Baixar as alterações remotas de todas as branches
~~~
git pull --all
~~~

Baixar as alterações remotas da branch especifica
~~~
git pull origin nameBranch
~~~

---

****2 - Adicionando arquivos****

- Adicionar todos os arquivos
~~~
git add .
~~~

- Adicionar somente um arquivo em especifico
~~~
git add arquive
~~~

---

****3 - Confirmar alteração****  
~~~
git commit -m "mensagem da confirmacao"
~~~

---

****4 - Enviar para o repositório remoto****
~~~
git push 
~~~