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
Cria um campo ForeignKey para ser usado em um Model.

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
Cria um campo CharField para ser usado em um Model.

Parâmetros
nome      |descrição                                    |tipo
----------|---------------------------------------------|----
label     |Rótulo do campo vísivel no template          |string
max_length|Tamanho máximo de string possível de armazenar|int

Retorna
tipo      |descrição
----------|---------
CharField |CharField criado

* create_MoneyField
~~~python
@staticmethod
def create_MoneyField(label, max_digits)
~~~
Cria um campo DecimalField com 2 casas decimais para ser usado em um Model. O objetivo é ser usado para campos de moeda.

Parâmetros
nome      |descrição                                         |tipo
----------|--------------------------------------------------|----
label     |Rótulo do campo vísivel no template               |string
max_digits|Quantidade máxima de digitos à esquerda da virgula|int

Retorna
tipo        |descrição
------------|---------
DecimalField|DecimalField criado

* create_DurationField
~~~python
@staticmethod
def create_DurationField(label)
~~~
Cria um campo DurationField para ser usado em um Model.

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
def create_EmailField(label="Email",required=False)
~~~
Cria um campo EmailField para um formulário.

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
Valida se o valor de um campo não é negativo, caso contrário chama a Exceção ValidationError.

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
Divide uma variável do tipo `timedelta` do python em quantidade de dias e o tempo restante em um string no formato `horas:minutos:segundos` (Ex: 12:20:30)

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
Atualiza periodicamente um ativo em um determinado intervalo de tempo. Além disso verifica e notifica o investidor se necessário com uma sugestão de compra ou venda baseado nos túneis de preço.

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
Representa um ativo escolhido por um investidor para acompanhamento.

> Atributos

nome      |descrição                                                  |tipo
----------|-----------------------------------------------------------|--------------
investor  |Investidor que escolheu o ativo                            |ForeignKey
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

Atributos
nome           |descrição                                                     |tipo
---------------|--------------------------------------------------------------|------
verbose_name   |Nome do Model visível no template                             |string
unique_together|Indica que os campos investor e ticker devem ser únicos juntos|list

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

nome |descrição        |tipo
-----|-----------------|----
price|Preço de uma ação|float

> Métodos
* clean
~~~python
def clean(self)
~~~
Ver [Creating forms from models](https://docs.djangoproject.com/en/3.2/topics/forms/modelforms/) e [Form and field validation](https://docs.djangoproject.com/en/3.2/ref/forms/validation/). 

Além dos lógica herdada, valida se `min_limit < max_limit`, o ativo foi encontrado e o limite máximo de solicitações a API REST não foi alcançado. Se não passar em alguma validação, então chama uma exceção.

> Classes internas
* Meta
~~~python
class Meta
~~~
Ver [Creating forms from models](https://docs.djangoproject.com/en/3.2/topics/forms/modelforms/).

Atributos
nome   |descrição                             |tipo
-------|--------------------------------------|----
model  |Model utilizado no ModelForm          |Model
fields |Campos a serem incluídos no formulário|string
exclude|Campos a serem excluídos do formulário|list

#### CustomUserCreationForm
Extende: [django.contrib.auth.forms.UserCreationForm](https://docs.djangoproject.com/en/3.2/topics/auth/default/#django.contrib.auth.forms.UserCreationForm)
~~~python
class CustomUserCreationForm(UserCreationForm)
~~~
Formulário customizado de cadastro de um usuário.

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

Salva os dados de um formulário válido na entidade respectiva no banco de dados.

> Classes internas
* Meta
~~~python
class Meta
~~~
Ver [Creating forms from models](https://docs.djangoproject.com/en/3.2/topics/forms/modelforms/).

Atributos
nome   |descrição                             |tipo
-------|--------------------------------------|----
model  |Model utilizado no ModelForm          |Model
fields |Campos a serem incluídos no formulário|string

## views
[source](https://github.com/PedroAntonioFS/Desafio-Inoa/blob/main/core/views.py)
### Classes
#### AssetsListView
Extende: [LoginRequiredMixin](https://docs.djangoproject.com/en/3.2/topics/auth/default/), [ListView](https://docs.djangoproject.com/en/3.2/ref/class-based-views/generic-display/#listview)
~~~python
class AssetsListView(LoginRequiredMixin, ListView)
~~~
Essa view lista os selecionados por um investidor.

> Atributos

nome         |descrição                            |tipo
-------------|-------------------------------------|------
template_name|Localização do template usado na view|string
model        |Model utilizado na view              f|Model

> Métodos
* get_queryset
~~~python
def  get_queryset(self)
~~~
Chama o método da classe pai e filtra o conjunto retornado por ativos do usuário corrente (investidor).

Retorna
tipo    |descrição
--------|--------------------------------------
QuerySet|Lista de ativos do investidor corrente

#### AddAssetView
Extende: [LoginRequiredMixin](https://docs.djangoproject.com/en/3.2/topics/auth/default/), [CreateView](https://docs.djangoproject.com/en/3.2/ref/class-based-views/generic-editing/#createview)
~~~python
class AddAssetView(LoginRequiredMixin, CreateView)
~~~
Essa view disponibiliza o formulário AssetForm pelo método 'GET' e valida o formulário no método 'POST', salva se válido ou retorna erro ao usuário se não válido.

> Atributos

nome         |descrição                                              |tipo
-------------|-------------------------------------------------------|---------
template_name|Localização do template usado na view                  |string
form_class   |ModelForm utilizado na view                            |ModelForm
success_url  |Link para redirecionar em caso de sucesso              |string
price        |Preço de um ativo a ser adicionado ou numeração de erro|float

> Métodos
* post
~~~python
def post(self, request, *args, **kwargs)
~~~
Busca o preço do ativo e depois executa o método da classe pai. Parâmetros e retorno verificar herança.

* get_form_kwargs
~~~python
def get_form_kwargs(self)
~~~
Executa o método da classe pai e adiciona o atributo `price` no dicionário kwargs. Parâmetros e retorno verificar herança.

* get_context_data
~~~python
def get_context_data(self, **kwargs)
~~~
Executa o método da classe pai e adiciona `day` e `remain_time` no dicionário de contexto. Parâmetros e retorno verificar herança.

* form_valid
~~~python
def form_valid(self, form)
~~~
Produz uma instância a partir do formulário, atribui o usuário corrente como investidor e o preço encontrado como preço do ativo, salva a instância e cria uma Thread para atualização periódica da cotação.

Parâmetros
nome|descrição           |tipo
----|--------------------|---------
form|Formulário utilizado|AssetForm

Retorna
tipo                |descrição
--------------------|------------------------------
HttpResponseRedirect|Redirecionamento para a resposta

#### UpdateAssetView
Extende: [LoginRequiredMixin](https://docs.djangoproject.com/en/3.2/topics/auth/default/), [UpdateView](https://docs.djangoproject.com/en/3.2/ref/class-based-views/generic-editing/#updateview)
~~~python
class UpdateAssetView(LoginRequiredMixin, UpdateView)
~~~
Essa view disponibiliza o formulário AssetForm pelo método 'GET' com uma instância e valida o formulário no método 'POST', salva se válido ou retorna erro ao usuário se não válido.

> Atributos

nome         |descrição                                              |tipo
-------------|-------------------------------------------------------|---------
template_name|Localização do template usado na view                  |string
form_class   |ModelForm utilizado na view                            |ModelForm
model        |Model utilizado na view                                |Model
success_url  |Link para redirecionar em caso de sucesso              |string
price        |Preço de um ativo a ser adicionado ou númeração de erro|float

> Métodos
* post
~~~python
def post(self, request, *args, **kwargs)
~~~
Busca o preço do ativo e depois executa o método da classe pai. Parâmetros e retorno verificar herança.

* get_form_kwargs
~~~python
def get_form_kwargs(self)
~~~
Executa o método da classe pai e adiciona o atributo `price` no dicionário kwargs. Parâmetros e retorno verificar herança.

* get_context_data
~~~python
def get_context_data(self, **kwargs)
~~~
Executa o método da classe pai e adiciona `day` e `remain_time` no dicionário de contexto. Parâmetros e retorno verificar herança.

* form_valid
~~~python
def form_valid(self, form)
~~~
Produz uma instância a partir do formulário, atualiza com o preço encontrado e salva a instância.

Parâmetros
nome|descrição           |tipo
----|--------------------|---------
form|Formulário utilizado|AssetForm

Retorna
tipo                |descrição
--------------------|---------
HttpResponseRedirect|Redirecionamento para a resposta

#### DeleteAssetView
Extende: [LoginRequiredMixin](https://docs.djangoproject.com/en/3.2/topics/auth/default/), [DeleteAssetView](https://docs.djangoproject.com/en/3.2/ref/class-based-views/generic-editing/#deleteview)
~~~python
class DeleteAssetView(LoginRequiredMixin, DeleteView)
~~~
Essa view deleta um ativo salvo por um investidor.

> Atributos

nome         |descrição                                              |tipo
-------------|-------------------------------------------------------|---------
template_name|Localização do template usado na view                  |string
model        |Model utilizado na view                                |Model
success_url  |Link para redirecionar em caso de sucesso              |string

#### CreateUserView
Extende: [CreateView](https://docs.djangoproject.com/en/3.2/ref/class-based-views/generic-editing/#createview)
~~~python
class CreateUserView(CreateView)
~~~
Essa view disponibiliza o formulário CustomUserCreationForm pelo método 'GET' e valida o formulário no método 'POST', salva se válido ou retorna erro ao usuário se não válido.

> Atributos

nome         |descrição                                              |tipo
-------------|-------------------------------------------------------|---------
template_name|Localização do template usado na view                  |string
form_class   |ModelForm utilizado na view                            |ModelForm
success_url  |Link para redirecionar em caso de sucesso              |string

## constants
Possui contantes utilizadas pelo app.

Contante               |descrição                                                     |tipo  |valor
-----------------------|--------------------------------------------------------------|------|-----
ASSET_NOT_FOUND_ERROR  |Indica que o ativo não foi encontrada pela API REST           |string|-1
API_REQUEST_LIMIT_ERROR|Indica que o limite de requisições à API REST foi alcançado   |string|-2

## apps
## Classes
#### CoreConfig
Extende [django.apps.AppConfig](https://docs.djangoproject.com/en/3.2/ref/applications/#django.apps.AppConfig)
~~~python
class CoreConfig(AppConfig)
~~~
"Objetos de configuração de uma aplicação armazenam meta-dados para uma aplicacão. Alguns atributos podem ser configurados nas subclasses AppConfig. Outros são definidos pelo Django e são somente para leitura." Retirado de [Configuração da aplicação](https://docs.djangoproject.com/pt-br/3.2/ref/applications/#application-configuration)

> Atributos

nome              |descrição                                                                                     |tipo
------------------|----------------------------------------------------------------------------------------------|------
name              |O caminho completo da aplicação para o Python                                                 |string
default_auto_field|O tipo implícito para chaves primárias a serem adicionadas aos modelos dentro deste aplicativo|string

Fonte: [Configuração da aplicação](https://docs.djangoproject.com/pt-br/3.2/ref/applications/#application-configuration)

> Métodos
* ready
~~~python
def ready(self)
~~~
Durante a inicialização é criado threads para a atualização de cada ativo cadastrado no banco de dados.

## poll_extra (templatetags/poll_extra.py)
## Funções
### format_timedelta_in_pt_br
~~~python
def format_timedelta_in_pt_br(timedelta)
~~~
Converte o tipo timedelta para uma string no formato `XX dias, XX:XX:XX` (Ex. 2 dias, 02:30:20)

> Atributos

nome     |descrição                             |tipo
---------|--------------------------------------|----
timedelta|timedelta a ser convertido e formatado|timedelta

> Métodos

tipo  |descrição
------|----------------
string|string formatada