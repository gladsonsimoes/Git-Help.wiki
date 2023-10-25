## Enviando Alteração do Projeto Clonado 

****1 - Verificar se alterações do repositório clonado está de acordo com remoto**** <br>

- Baixar as alterações remotas de todas as branches
~~~
git pull --all
~~~

Esse primeiro procedimento é para evitar conflitos de alterações , desse modo diminui a probalidade de dar erro por conflito , em algum momento você poderá se reparar com erro de conflito pois esse comando é necessário antes de fazer alteração no projeto, já aconteceu comigo de mexer em um projeto compartilhado e os meus colegas fizeram alterações no repositório no arquivo que eu estava mexendo , só que na minha máquina estava desatualizado e quando eu enviava dava problema por conflito e eu tinha que decidir qual linha de código deixar para ser enviado no projeto compartilhado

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