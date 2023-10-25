## Enviando Alteração do Projeto Clonado 

***1 - Verificar se alterações do repositório clonado está de acordo com remoto****

Baixar todas alterações de todas as branches do repositório remoto
~~~
git pull --all
~~~

Baixar as alterações da branch main na branch escolhida
~~~
git pull origin main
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