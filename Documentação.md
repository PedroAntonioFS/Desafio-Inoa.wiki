# Glossário

> [core](#core)

> 1. [facade](#facade)

> 2. [utils](#utils)

> 3. [models](#models)

> 4. [forms](#forms)

> 5. [views](#views)

# core
## facade
[source](https://github.com/PedroAntonioFS/Desafio-Inoa/blob/main/core/facade.py)
### Classes
#### ModelFacade
#### DjangoExceptionsFacade
#### HttpFacade
#### MailFacade
#### FormFacade
#### B3Facade

### Funções
#### validate_negative

## utils
[source](https://github.com/PedroAntonioFS/Desafio-Inoa/blob/main/core/utils.py)
### Classes
#### BaseAssetNotifier
~~~python
class BaseAssetNotifier(asset)
~~~
Classe base de envio de notificações por e-mail para usuários, serve como interface para outras classes de envio de e-mail.

> Parâmetros

nome |descrição                                                                           |tipo
-----|------------------------------------------------------------------------------------|----
asset|Objeto relacionado ao envio do email, possui informações a serem inseridas no e-mail|Asset

> Atributos

nome    |descrição                                                                           |tipo
--------|------------------------------------------------------------------------------------|----
asset   |Objeto relacionado ao envio do email, possui informações a serem inseridas no e-mail|Asset
investor|Investor a quem será enviado o e-mail                                               |User

> Métodos
* get_message

~~~python
def get_message(self)
~~~
Retorna a messagem a ser usada no e-mail. Não há implementação aqui, esse trabalho foi alocado aos filhos dessa classe.

* send_email
~~~python
def send_email(self)
~~~
Envia um e-mail.

Não há parâmetros ou retorno.

#### SellAssetNotifier
Extende: [BaseAssetNotifier](#BaseAssetNotifier)
~~~python
class SellAssetNotifier(BaseAssetNotifier)
~~~

Notificar com sugestão de venda de um ativo para um investidor.

> Atributos

nome    |descrição                                                                                                    |tipo
--------|-------------------------------------------------------------------------------------------------------------|----
subject | Assunto do e-mail                                                                                           |string
message | Messagem com sugestão de venda de um ativo. Possui espaços para preencher com dados do ativo e do investidor|string

> Métodos
~~~python
def get_message(self)
~~~

* Completa a messagem com os dados do ativo e do investidor.

Retorna
tipo  |descrição
------|------------------
string|mensagem do e-mail

#### BuyAssetNotifier

### Funções
#### split_timedelta
~~~python 
def split_timedelta(timedelta)
~~~
Divide uma variável do tipo `timedelta` do python em quantidade de dias e o tempo restante em um string no formato `horas:minutos:segundo` (Ex: 12:20:30)

> Parâmetros

nome     |descrição               |tipo
---------|------------------------|---------
timedelta|Variável a ser formatada|timedelta

> Retorna

tipo   |descrição 
-------|-----------------------------------
inteiro|Quantidade de dias
string |Horas, minutos e segundos restantes

#### timed_asset_update

## models
[source](https://github.com/PedroAntonioFS/Desafio-Inoa/blob/main/core/models.py)
### Classes
#### Asset
## forms
[source](https://github.com/PedroAntonioFS/Desafio-Inoa/blob/main/core/forms.py)
### Classes
#### AssetForm
#### CustomUserCreationForm
## views
[source](https://github.com/PedroAntonioFS/Desafio-Inoa/blob/main/core/views.py)
### Classes
#### AssetsListView
#### AddAssetView
#### UpdateAssetView
#### DeleteAssetView
#### CreateUserView