<!-- GIT INIT -->
<div>
<h2 align="center"> git init </h2>
<div align="center"><b> Inicializar seu projeto como repositório git localmente </b></div><br>
        
Inicializar repositorio local com o diretorio atual    
~~~
git init
~~~
Criar um repositorio local com nome de escolha
~~~
git init nameRepository        
~~~        
     
</a>
</div>
<hr>
<br>


<!-- GIT CLONE -->                
<div>     
<h2 align="center"> git clone </h2>
<div align="center"><b> Clonar um repositório remoto </b><br>
O comando "git clone" é utilizado a qualquer momento que se deseja clonar um repositório para começar a trabalhar diretamente sobre ele:
</div><br>
        
<b> HTTPS: </b>
~~~
git clone https://linkrepository
~~~        

<b> Recursive - arquivos em submodulos no github </b>
```
git clone --recursive link_of_repo
```

<b> Obs: A cópia local criada através de um clone trabalha como se tivéssemos criado um repositório utilizando o "git init". A única diferença é que recebemos o histórico do repositório remoto até o ponto que o clone foi criado! </b>

</a>
</div>
<hr>
<br>

<!-- GIT REMOTE -->
<div>
<a name="remote">
<h2 align="center"> git remote </h2>
<div align="center"><b> Criar conexão com o repositório remoto </b></div><br>
        
Comando para cria conexão com o repositório remoto:
~~~
git remote add origin https://github.com/yourUser/project.git
~~~   
</a>
</div>
<hr>
<br>

<!-- GIT PULL -->
<div>
<h2 align="center"> git pull </h2>
<div align="center"><b> aixar todas as alterações e arquivos que foram atualizado no repositório remoto </b></div><br>

Baixar todas alterações de todas as branches:
~~~
git pull --all
~~~

Baixar as alterações da branch main na branch escolhida:
~~~
git pull origin main
~~~
        
<b> Exemplo:  Quando você faz alterações e as modificações dos arquivos no repositório remoto e você deseja que estes arquivos atualizados estejam no repositório local. para isto utilizamos o git pull</b>        
</a>
</div>
<hr>
<br>

<!-- GIT FETCH -->
<div>
<a name="fetch">
<h2 align="center"> git fetch </h2>
<h4 align="center"> Baixar todo o histórico de alterações do repositório remoto</h4>
<br>
        
~~~
git fetch
~~~
<b> Exemplo: Eu quero que todo o histórico de alterações que foram realizados no repositório remoto esteja no repositório local. para isso utilizamos o git fetch </b>        
        
</a>
</div>
<br> 

<!-- GIT ADD -->
<div>
<a name="addFiles"></a>
<h2 align="center"> git add </h2>  
<h4 align="center"> Adicionar novos arquivos e as alterações </h4>          
<br>
        
<p> Arquivo específico: 

~~~git          
git add seuArquivo
~~~
        
</p>
<p> Adicionar arquivos novos e modificados e retirar os deletados. (muito usado para adicionar os arquivos atualizados e modificado ) 

~~~git
git add .
~~~

</p>
<p> Adicionar todos os arquivos novos e/ou modificados ao repositório. (um pouco semelhante ao comando anterior) 

~~~git          
git add * 
~~~

</p>        
<p> Adicionar todos os arquivos <b> novos </b>, <b> modificados </b> e inclusive os <b> deletados </b>

~~~git
git add -A
~~~

</p>        
</a>
</div>

<!-- GIT COMMIT -->
<div>
<a name="commit">

<h2 align="center"> git commit </h2>  
<h4 align="center"> Confirmação das alterações </h4>
<p> realizar um commit do arquivo </p>

~~~git
git commit -a -m “mensagem do commit”
~~~

<p> Ver commits </p>

~~~
git log
~~~

</a>
</div>

<!-- GIT STATUS -->
<div>
<a name="status">
<h2 align="center"> git status </h2>  
<h4 align="center"> ver arquivos confirmados </h4>

~~~git
git status
~~~

</a>      
</div>

<!-- GIT PUSH -->
<div>
<a name="push">
<br> 
<h2 align="center"> git push </h2>  
<h4 align="center"> Enviar a confirmação do repositório local para o repositório remoto </h4>  
<br>        
  
Envia as alterações para o repositório remoto  ( branch atual escolhida ):
~~~
git push
~~~

<p> Envia as alterações para o repositório remoto ( escolhendo a branch ) 

~~~
git push -u username [branch name]
~~~

Enviar uma ramificação por push para o repositório remoto
~~~
git push origin [branch name]
~~~

</p>
</a>
</div>

<!-- GIT LOG -->
<div>
<a name="status">
<h2 align="center"> git log </h2>  
<h4 align="center"> ver as ultimas confirmações </h4>

~~~git
git log
~~~

</a>      
</div>

<!-- GIT BRANCH -->
<div>
<a name="branch">
<br>
<h2 align="center"> git branch </h2>
<h4 align="center"> Ramificações do git </h4>        
<br>

#### Ver branches remotas:
~~~
git branch -r
~~~

### Sicronizar as branches remota 
~~~
git branch -a
~~~

#### Ver branches local              
~~~      
git branch  
~~~

#### criar uma nova branch
~~~
git branch [nome-da-branch]
~~~    

</a> 

<!-- GIT CHECKOUT --> 
<a name="checkout">
<br>
<h2 align="center"> git checkout </h2>
<h4 align="center"> Selecionar Branch </h4>        
<br>
        
#### selecionar uma branch
~~~  
git checkout nomeDaBranch 
~~~  

#### voltar para ultima branch selecionada
~~~ 
git checkout -  
~~~
        
</a>

<!-- GIT MERGE --> 
<a name="merge">
<br>
<h2 align="center"> git merge </h2>
<h4 align="center"> Mesclar Ramificação - Merge Branch </h4>        
<br>
        
#### Mesclagem  de uma branch na branch atual
~~~
git merge [nome da branch]
~~~

#### Faz um merge de uma branch em outra branch  
~~~  
git merge [source branch] [branch alvo]  
~~~  
        
</a>  
</div>