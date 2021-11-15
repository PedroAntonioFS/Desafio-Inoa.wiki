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
Fachada para o módulo django.db.models do django. Seus métodos são estáticos.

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
max_length|Tamanho máxim de string possível de armazenar|int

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
max_digits|Quantidade máxima de digitas à esquerda da virgula|int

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
nome                |descrição           |tipo
--------------------|--------------------|----
model               |Model fonte da busca|string

Retorna
tipo    |descrição
--------|---------
QuerySet|Conjunto das intâncias encontradas

#### DjangoExceptionsFacade
~~~python
class DjangoExceptionsFacade
~~~
Fachada para as exceções do django. Seus métodos são estáticos.

> Métodos
* raise_ValidationError
~~~python
@staticmethod
def raise_ValidationError(message)
~~~
Chama a exceção ValidationError.

Parâmetros
nome   |descrição                                     |tipo
-------|----------------------------------------------|----
message|Messagem a ser visualizada na messagem de erro|string

#### HttpFacade
~~~python
class HttpFacade
~~~
Fachada para o módulo django.http do django. Seus métodos são estáticos.

> Métodos
* call_redirect
~~~python
@staticmethod
def call_redirect(url)
~~~
Retorna um objeto do tipo HttpResponseRedirect para redirecionar o acesso para algum url.

Parâmetros
nome   |descrição           |tipo
---|------------------------|----
url|Url para onde redicionar|string

Retorna
tipo                |descrição
--------------------|---------
HttpResponseRedirect|Resposta Http do servidor com o redirecionamento

#### MailFacade
~~~python
class MailFacade
~~~
Fachada para o módulo django.core.mail do django. Seus métodos são estáticos.

> Métodos
* call_send_mail
~~~python
@staticmethod
def call_send_mail(subject, message, from_email, recipient_list)
~~~
Faz uma chamada à função send_mail para enviar um e-mail.

Parâmetros
nome          |descrição                 |tipo
--------------|--------------------------|----
subject       |Assunto do e-mail         |string
message       |Corpo do e-mail (messagem)|string
from_email    |Remetente do e-mail       |string
recipient_list|Destinatários do e-mail   |list

#### FormFacade
~~~python
class FormFacade
~~~
Fachada para o módulo django.forms do django. Seus métodos são estáticos.

> Métodos
~~~python
@staticmethod
def create_email_field(label="Email",required=False)
~~~
Cria um campo de e-mail para um formulário.

Parâmetros
nome    |descrição                          |tipo
--------|-----------------------------------|----
label   |Rótulo do campo vísivel no template|string
required|Especifica se o campo é obrigatório|boolean

Retorna
tipo      |descrição
----------|---------
EmailField|Campo de e-mail criado

#### B3Facade
~~~python
class B3Facade
~~~
Fachada para acesso à API REST [ALPHA VANTAGE](https://www.alphavantage.co/). Seus métodos são estáticos.

> Métodos
* get_asset_price
~~~python
@staticmethod
def get_asset_price(asset)
~~~
Busca o preço de um ativo. Se não encontrar o ativo retorna a constante ASSET_NOT_FOUND_ERROR (valor -1) ou se ultrapassar o limite de pedidos da API retorna API_REQUEST_LIMIT_ERROR (valor -2)

Parâmetros
nome |descrição           |tipo
-----|--------------------|----
asset|Ativo fonte da busca|Asset

Retorna
tipo |descrição
-----|---------
float|Preço do ativo ou númeração indicando erro.

### Funções
#### validate_negative
~~~python
def validate_negative(value)
~~~
Valida se o valor de um campo não é negatio, caso contrário chama a Exceção ValidationError.

Parâmetros
nome |descrição           |tipo
-----|--------------------|----
value|Valor a ser validado|float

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

tipo  |descrição 
------|-----------------------------------
int   |Quantidade de dias
string|Horas, minutos e segundos restantes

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
Extende: [django.db.models.Model](https://docs.djangoproject.com/en/3.2/ref/models/instances/#django.db.models.Model)
~~~python
class Asset(models.Model)
~~~
Representa um ativo salvo por investidor no banco de dados para acompanhamento.

> Atributos

nome      |descrição                                                  |tipo
----------|-----------------------------------------------------------|--------------
investor  |Investidor que salvou o ativo                              |ForeignKey
ticker    |Ticker que representa o ativo na B3                        |CharField
price     |Preço do ativo na B3                                       |DecimalField
max_limit |Limite no preço para indicar sugestão de venda do ativo    |DecimalField
max_limit |Limite no preço para indicar sugestão de compra do ativo   |DecimalField
sleep_time|Periodicidade de atualização do preço do ativo pelo sistema|DurantionField

> Classes internas
* Meta
~~~python
class Meta
~~~
Ver [Model instace reference](https://docs.djangoproject.com/en/3.2/ref/models/instances/#django.db.models.Model) e [Model Meta Options](https://docs.djangoproject.com/en/3.2/ref/models/options/)

## forms
[source](https://github.com/PedroAntonioFS/Desafio-Inoa/blob/main/core/forms.py)
### Classes
#### AssetForm
Extende: [django.forms.ModelForm](https://docs.djangoproject.com/en/3.2/topics/forms/modelforms/)
~~~python
class AssetForm(ModelForm)
~~~
Formulário para um Ativo.

> Atributos

Além dos herdados de ModelFrom

nome |descrição        |tipo
-----|-----------------|----
price|Preço de uma ação|float

> Métodos
* clean
~~~python
def clean(self)
~~~
Ver [Creating forms from models](https://docs.djangoproject.com/en/3.2/topics/forms/modelforms/) e [Form and field validation](https://docs.djangoproject.com/en/3.2/ref/forms/validation/). 

> Classes internas
* Meta
~~~python
class Meta
~~~
Ver [Creating forms from models](https://docs.djangoproject.com/en/3.2/topics/forms/modelforms/).

#### CustomUserCreationForm
Extende: [django.contrib.auth.forms.UserCreationForm](https://docs.djangoproject.com/en/3.2/topics/auth/default/#django.contrib.auth.forms.UserCreationForm)
~~~python
class CustomUserCreationForm(UserCreationForm)
~~~
Formulário de cadastro de um usuário.

> Atributos

nome |descrição        |tipo
-----|-----------------|----------
email|E-mail do usuário|EmailField

> Métodos
* save
~~~python
def save(self, commit=True)
~~~
Ver [Creating forms from models](https://docs.djangoproject.com/en/3.2/topics/forms/modelforms/).

> Classes internas
* Meta
~~~python
class Meta
~~~
Ver [Creating forms from models](https://docs.djangoproject.com/en/3.2/topics/forms/modelforms/).

## views
[source](https://github.com/PedroAntonioFS/Desafio-Inoa/blob/main/core/views.py)
### Classes
#### AssetsListView
Extende: [LoginRequiredMixin](https://docs.djangoproject.com/en/3.2/topics/auth/default/), [ListView](https://docs.djangoproject.com/en/3.2/ref/class-based-views/generic-display/#listview)
~~~python
class AssetsListView(LoginRequiredMixin, ListView)
~~~

> Atributos

#### AddAssetView
Extende: [LoginRequiredMixin](https://docs.djangoproject.com/en/3.2/topics/auth/default/), [CreateView](https://docs.djangoproject.com/en/3.2/ref/class-based-views/generic-editing/#createview)
~~~python
class AddAssetView(LoginRequiredMixin, CreateView)
~~~

#### UpdateAssetView
Extende: [LoginRequiredMixin](https://docs.djangoproject.com/en/3.2/topics/auth/default/), [UpdateView](https://docs.djangoproject.com/en/3.2/ref/class-based-views/generic-editing/#updateview)
~~~python
class UpdateAssetView(LoginRequiredMixin, UpdateView)
~~~

#### DeleteAssetView
Extende: [LoginRequiredMixin](https://docs.djangoproject.com/en/3.2/topics/auth/default/), [DeleteAssetView](https://docs.djangoproject.com/en/3.2/ref/class-based-views/generic-editing/#deleteview)
~~~python
class DeleteAssetView(LoginRequiredMixin, DeleteView)
~~~

#### CreateUserView
Extende: [CreateView](https://docs.djangoproject.com/en/3.2/ref/class-based-views/generic-editing/#createview)
~~~python
class CreateUserView(CreateView)
~~~
