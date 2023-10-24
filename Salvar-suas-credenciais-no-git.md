### 1 - Definir salvamento de sua credencial:

- Salvar de forma permanente
~~~
git config --global credential.helper store
~~~

- Salvar temporariamente:
~~~
git config --global credential.helper 'cache --timeout=600'
~~~

### 2 - Definir de que jeito irá se salvo suas credenciais:

Você pode escolher uma das opções listadas para armazenar suas credenciais. Vou explicar um pouco sobre cada uma:

1. `secretservice`: Este método utiliza o serviço de segredos do freedesktop.org, que geralmente requer uma interface gráfica. Se você estiver usando um ambiente de desktop Linux, essa opção pode ser adequada.

2. `gpg`: Este método permite armazenar as credenciais usando o GPG (GNU Privacy Guard) e o `pass`, um gerenciador de senhas. Você precisará configurar o GPG e o `pass` para usá-lo.

3. `cache`: Esta opção armazena temporariamente as credenciais na memória do Git. No entanto, as credenciais não são persistentes e serão esquecidas após um tempo.

4. `plaintext`: Essa opção armazena as credenciais em arquivos de texto simples. Ela é considerada insegura, pois as credenciais são armazenadas em texto simples no disco. Evite usar essa opção, a menos que você tenha boas razões para fazê-lo e esteja ciente dos riscos de segurança.


Para configurar uma das opções, você pode usar os seguintes comandos Git:


<b> Para Entrar com sua conta em um navegador: </b>
```bash
git config --global credential.credentialStore secretservice
```

ou

```bash
git config --global credential.credentialStore gpg
```

ou

```bash
git config --global credential.credentialStore cache
```

Escolha a opção que melhor atenda às suas necessidades e às configurações do seu sistema. Depois de configurar a opção desejada, você deve conseguir clonar o repositório do GitHub sem problemas de autenticação.