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
~~~python
class ModelFacade
~~~
Fachada para o módulos models do django.

> Métodos
* create_ForeignKey
~~~python
@staticmethod
def create_ForeignKey(to)
~~~
Cria um campo de ForeignKey para ser usado em um Model.

Parâmetros
nome|descrição                       |tipo
----|--------------------------------|----
to  |Model fonte da chave estrangeira|Model

Retorna
tipo      |descrição
----------|---------
ForeignKey|ForeignKey criado

* create_CharField
~~~python
@staticmethod
def create_CharField(label, max_length)
~~~
Cria um campo de CharField para ser usado em um Model.

Parâmetros
nome      |descrição                                    |tipo
----------|---------------------------------------------|----
label     |Rótulo do campo vísivel no template          |string
max_length|Tamanho máxim de string possível de armazenar|inteiro

Retorna
tipo      |descrição
----------|---------
CharField |CharField criado

* create_MoneyField
~~~python
@staticmethod
def create_MoneyField(label, max_digits)
~~~
Cria um campo de DecimalField com 2 casas decimais para ser usado em um Model. O objetivo é ser usado para campos de moeda.

Parâmetros
nome      |descrição                                         |tipo
----------|--------------------------------------------------|----
label     |Rótulo do campo vísivel no template               |string
max_digits|Quantidade máxima de digitas à esquerda da virgula|inteiro

Retorna
tipo        |descrição
------------|---------
DecimalField|DecimalField criado

* create_DurationField
~~~python
@staticmethod
def create_DurationField(label)
~~~
Cria um campo de DurationField para ser usado em um Model.

Parâmetros
nome      |descrição                                         |tipo
----------|--------------------------------------------------|----
label     |Rótulo do campo vísivel no template               |string

Retorna
tipo         |descrição
-------------|---------
DurationField|DurationField criado

* get_object
~~~python
@staticmethod
def get_object(model, *args, **kwargs)
~~~
Busca uma instância de um Model

Parâmetros
nome                |descrição                                                                               |tipo
--------------------|----------------------------------------------------------------------------------------|----
model               |Model fonte da busca                                                                    |Model
*args, **kwargs     |Listas de argumentos genéricos. Dessa forma é possível buscar por meio de algum atributo|dict

Retorna
tipo  |descrição
------|---------
Object|Instância encontrada

* get_all_objects
~~~python
@staticmethod
def get_all_objects(model)
~~~
Lista todas as instâncias de um Model

Parâmetros
nome                |descrição                                                                               |tipo
--------------------|----------------------------------------------------------------------------------------|----
model               |Model fonte da busca                                                                    |string

Retorna
tipo    |descrição
--------|---------
QuerySet|Conjunto das intâncias encontradas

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

Notificador com sugestão de venda de um ativo para um investidor.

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
Extende: [BaseAssetNotifier](#BaseAssetNotifier)
~~~python
class BuyAssetNotifier(BaseAssetNotifier)
~~~

Notificador com sugestão de compra de um ativo para um investidor.

> Atributos

nome    |descrição                                                                                                     |tipo
--------|--------------------------------------------------------------------------------------------------------------|----
subject | Assunto do e-mail                                                                                            |string
message | Messagem com sugestão de compra de um ativo. Possui espaços para preencher com dados do ativo e do investidor|string

> Métodos
~~~python
def get_message(self)
~~~

* Completa a messagem com os dados do ativo e do investidor.

Retorna
tipo  |descrição
------|------------------
string|mensagem do e-mail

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
~~~python 
def timed_asset_update(asset)
~~~
Atualiza periodicamente um ativo em um determinado intervalo de tempo. Além disso verifica notifica o investidor se necessário com uma sugestão de compra ou venda baseado nos túneis de preço.

> Parâmetros

nome     |descrição               |tipo
---------|------------------------|---------
asset    |Ativo a ser atualizado  |Asset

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