# type fields

## Campos de texto 

#### charfield 
O CharField é um campo de string usado para armazenar textos curtos ou médios em um modelo do Django.
>> from django.db import models

    class Cliente(models.Model):
        nome = models.CharField(
            max_length=150,
            unique=True,
            null=False,
            blank=False,
            help_text="Nome completo do cliente",
            db_collation="utf8_general_ci"
        )


#### TextField 
É um campo destinado a texto extenso, como descrições, artigos, comentários ou qualquer conteúdo que ultrapasse o limite prático de um CharField.1

- CharField → tem argumentos próprios (max_length, db_collation).

- TextField → não tem argumentos próprios; só aceita os genéricos de Field.

- Se você precisa limitar o tamanho do texto, deve usar CharField.

>> from django.db import models

    class Artigo(models.Model):
        titulo = models.CharField(max_length=200)
        conteudo = models.TextField()  # texto longo, sem limite real


## Campos de numeros 

#### IntergerField

É um campo que guarda valores inteiros no banco de dados.

Os valores permitidos dependem do banco de dados utilizado, mas há uma faixa comum garantida:

De -2.147.483.648 até 2.147.483.647 (intervalo de 32 bits).

Essa faixa é compatível com todos os bancos suportados pelo Django.


🔹 Comportamento em formulários
O widget padrão nos formulários é:

NumberInput → quando localize=False.

TextInput → quando localize=True.

Ex:

>> from django.db import models

    class Pedido(models.Model):
        quantidade = models.IntegerField(
            default=1,
            help_text="Número de itens solicitados"
        )


#### floatfield

É um campo que guarda números reais representados em Python pelo tipo float.

Serve para valores que podem ter casas decimais, mas sem a precisão rígida de um número decimal fixo.

🔹 Comportamento em formulários
O widget padrão nos formulários é:

NumberInput → quando localize=False.

TextInput → quando localize=True.

Isso significa que, por padrão, o campo aparece como uma caixa de entrada numérica, mas pode ser tratado como texto dependendo da configuração de localização

Ex:

>> from django.db import models

    class Produto(models.Model):
        peso = models.FloatField(
            null=False,
            help_text="Peso em quilogramas (aceita decimais)"
        )
        preco = models.DecimalField(
            max_digits=10,
            decimal_places=2,
            help_text="Preço com precisão monetária"
        )



#### Decimalfield

É um campo que guarda números decimais exatos, representados em Python pelo tipo Decimal.

Diferente do FloatField, que usa o tipo float e pode sofrer com imprecisões binárias, o DecimalField é ideal para valores que exigem precisão rigorosa, como preços, valores financeiros ou medidas científicas.

Ex: 

    from django.db import models

    class Produto(models.Model):
        nome = models.CharField(max_length=100)
        preco = models.DecimalField(max_digits=10, decimal_places=2)

O DecimalField é usado para números decimais precisos, com dois parâmetros obrigatórios:

max_digits → total de dígitos permitidos.

decimal_places → número de casas decimais.

É a escolha certa para valores financeiros ou qualquer situação em que a precisão seja crítica.

## Campos data e hora 

#### Datefield

É um campo que guarda apenas a data (ano, mês e dia), sem componente de hora.

No banco de dados, é mapeado para o tipo de coluna correspondente (DATE).

Em formulários, o widget padrão é um DateInput, e no admin do Django aparece com um calendário e atalho para “Hoje”.


🔹 Argumentos opcionais específicos
auto_now

Define automaticamente o valor do campo como a data atual toda vez que o objeto é salvo.

Útil para marcar última modificação.

Observação: só é atualizado quando se chama Model.save(). Se você usar QuerySet.update(), o campo não será atualizado automaticamente.

auto_now_add

Define automaticamente o valor do campo como a data atual na criação do objeto.

Útil para marcar data de criação.

Ignora qualquer valor que você tente atribuir manualmente na criação.

Se quiser poder modificar depois, use default=date.today em vez de auto_now_add=True.

default

Permite definir um valor padrão manualmente.

Exemplo:

Para DateField: default=date.today

Para DateTimeField: default=timezone.now


>> from django.db import models
    **from datetime import date**

    class Artigo(models.Model):
        titulo = models.CharField(max_length=200)
        criado_em = models.DateField(auto_now_add=True)   # data de criação
        atualizado_em = models.DateField(auto_now=True)   # última modificação
        publicado_em = models.DateField(default=date.today)  # valor padrão manual

#### DateTimefield

É um campo que guarda data e hora completas, representadas em Python por objetos datetime.datetime.

No banco de dados, é mapeado para o tipo correspondente (DATETIME ou similar).

É útil para registrar momentos exatos, como data de criação, atualização ou eventos com horário definido.

🔹 Argumentos opcionais
O DateTimeField aceita os mesmos argumentos extras que o DateField:

auto_now

Define automaticamente o valor como a data/hora atual sempre que o objeto é salvo.

Útil para marcar última modificação.

auto_now_add

Define automaticamente o valor como a data/hora atual na criação do objeto.

Útil para marcar data de criação.

default

Permite definir um valor padrão manualmente, geralmente com timezone.now.

from django.db import models
from django.utils import timezone

class Evento(models.Model):
    titulo = models.CharField(max_length=200)
    criado_em = models.DateTimeField(auto_now_add=True)   # data/hora de criação
    atualizado_em = models.DateTimeField(auto_now=True)   # data/hora da última modificação
    inicio = models.DateTimeField(default=timezone.now)   # valor padrão configurado


#### Timefield

É um campo que guarda apenas a hora do dia, representada em Python por objetos datetime.time.

Diferente de DateField (que guarda apenas a data) e DateTimeField (que guarda data e hora), o TimeField foca exclusivamente no componente tempo (horas, minutos, segundos).

🔹 Argumentos opcionais
O TimeField aceita os mesmos argumentos de auto-preenchimento que o DateField:

auto_now

Define automaticamente o valor como o horário atual sempre que o objeto é salvo.

Útil para marcar a última modificação de um registro.

- auto_now_add

Define automaticamente o valor como o horário atual na criação do objeto.

Útil para registrar o horário de criação.

- default (herdado de Field)

Permite definir um valor padrão manualmente, caso não queira usar os automáticos.

EX:

from django.db import models
from datetime import time

class Aula(models.Model):
    inicio = models.TimeField(auto_now_add=True)   # horário de início da criação
    fim = models.TimeField(default=time(12, 0))    # valor padrão: 12h00

- inicio: recebe automaticamente o horário atual na criação.

- fim: usa um valor padrão definido manualmente (12:00).


## Campos de relacionamento

#### Foreinkeyfield

1. Relacionamento Um-para-Muitos (One-to-Many)

Esse é o tipo mais comum de relacionamento. Ele é feito através da chave estrangeira (ForeignKey). Ou seja, um modelo pode ter várias instâncias relacionadas a outro modelo, mas o contrário não é verdadeiro.

Exemplo:

Imagine que você tem dois modelos: Autor e Livro. Cada autor pode escrever vários livros, mas cada livro só pode ter um autor. Então, você usaria uma chave estrangeira no modelo de Livro.

from django.db import models

class Autor(models.Model):
    nome = models.CharField(max_length=100)
    
    def __str__(self):
        return self.nome

class Livro(models.Model):
    titulo = models.CharField(max_length=200)
    autor = models.ForeignKey(Autor, on_delete=models.CASCADE)  # Chave estrangeira

    def __str__(self):
        return self.titulo

Explicação:

O modelo Livro tem uma chave estrangeira para o modelo Autor. Isso significa que cada livro está associado a um autor.

on_delete=models.CASCADE significa que, se o autor for deletado, todos os livros associados a ele também serão deletados. Você pode usar outros comportamentos como SET_NULL ou PROTECT, dependendo da lógica do seu aplicativo.

#### Manytomanyfield


2. Relacionamento Muitos-para-Muitos (Many-to-Many)

Este tipo de relacionamento é usado quando um modelo pode estar relacionado a vários outros modelos, e vice-versa. Para isso, o Django oferece o campo ManyToManyField.

Exemplo:

Agora, imagine que temos um modelo Aluno e Curso. Um aluno pode estar matriculado em vários cursos, e cada curso pode ter vários alunos. Isso é um relacionamento muitos-para-muitos.

class Aluno(models.Model):
    nome = models.CharField(max_length=100)
    
    def __str__(self):
        return self.nome

class Curso(models.Model):
    nome = models.CharField(max_length=100)
    alunos = models.ManyToManyField(Aluno)  # Relacionamento muitos-para-muitos

    def __str__(self):
        return self.nome

Explicação:

O modelo Curso possui um campo ManyToManyField, que cria uma tabela intermediária automaticamente para associar alunos aos cursos.

Cada aluno pode se inscrever em vários cursos, e cada curso pode ter vários alunos.

#### OneToOnefield


3. Relacionamento Um-para-Um (One-to-One)

Esse tipo de relacionamento é usado quando um modelo está relacionado a um único registro de outro modelo, e vice-versa. Para isso, usamos o campo OneToOneField.

Exemplo:

Imagine que você tem um modelo Pessoa e um modelo Perfil. Cada pessoa tem um único perfil, e cada perfil pertence a uma única pessoa.

class Pessoa(models.Model):
    nome = models.CharField(max_length=100)

    def __str__(self):
        return self.nome

class Perfil(models.Model):
    pessoa = models.OneToOneField(Pessoa, on_delete=models.CASCADE)  # Relacionamento um-para-um
    data_nascimento = models.DateField()
    
    def __str__(self):
        return f"Perfil de {self.pessoa.nome}"

Explicação:

O modelo Perfil possui um campo OneToOneField que cria uma relação um-para-um entre Pessoa e Perfil.

Se a pessoa for deletada, o perfil associado será também deletado, devido ao on_delete=models.CASCADE.

Considerações importantes sobre relacionamentos:

Consultas (Queries):

O Django permite que você faça consultas facilmente entre modelos relacionados usando querysets.

Para um relacionamento de chave estrangeira (um-para-muitos), você pode acessar o modelo relacionado assim:

autor = Autor.objects.get(id=1)
livros_do_autor = autor.livro_set.all()  # Todos os livros de um autor específico


Para relacionamentos muitos-para-muitos, você pode fazer assim:

curso = Curso.objects.get(id=1)
alunos_do_curso = curso.alunos.all()  # Todos os alunos de um curso específico


Admin:

O Django Admin facilita a visualização e o gerenciamento de modelos com relacionamentos. Ao criar um relacionamento, o Django automaticamente adiciona campos de pesquisa relacionados no admin.

Exemplo Completo:

Aqui está um exemplo completo usando os três tipos de relacionamento no Django:

from django.db import models

class Autor(models.Model):
    nome = models.CharField(max_length=100)

    def __str__(self):
        return self.nome

class Livro(models.Model):
    titulo = models.CharField(max_length=200)
    autor = models.ForeignKey(Autor, on_delete=models.CASCADE)

    def __str__(self):
        return self.titulo

class Aluno(models.Model):
    nome = models.CharField(max_length=100)

    def __str__(self):
        return self.nome

class Curso(models.Model):
    nome = models.CharField(max_length=100)
    alunos = models.ManyToManyField(Aluno)

    def __str__(self):
        return self.nome

class Perfil(models.Model):
    pessoa = models.OneToOneField(Aluno, on_delete=models.CASCADE)
    data_nascimento = models.DateField()

    def __str__(self):
        return f"Perfil de {self.pessoa.nome}"

Resumo:

    ForeignKey: Relacionamento um-para-muitos (um autor pode escrever vários livros, mas cada livro tem um único autor).

    ManyToManyField: Relacionamento muitos-para-muitos (alunos podem estar em vários cursos e cursos podem ter vários alunos).

    OneToOneField: Relacionamento um-para-um (uma pessoa tem um único perfil e cada perfil pertence a uma única pessoa).

## Campos de boleano

### Boleanfield

O que é:  
Um campo usado para armazenar valores booleanos (verdadeiro ou falso).
No Python, isso corresponde a True ou False.

Comportamento em formulários:

O widget padrão é um CheckboxInput (caixa de seleção).

Se null=True, o Django usa NullBooleanSelect, permitindo três estados: True, False e NULL (indefinido).

Valor padrão:

Se você não definir default, o valor padrão será None.

Isso significa que o campo pode começar sem valor até ser explicitamente preenchido.

Exemplo prático:

>> from django.db import models

    class Usuario(models.Model):
        ativo = models.BooleanField(default=True)  # True/False
        verificado = models.BooleanField(null=True)  # True/False/None




### NullBooleanfield

É um campo que guarda três estados possíveis:

True → verdadeiro

False → falso

None → desconhecido/nulo

Diferente do BooleanField, que normalmente aceita apenas True ou False, o NullBooleanField permite explicitamente o valor nulo.

🔹 Comportamento padrão
Widget padrão:

Usa NullBooleanSelect, um seletor com três opções (Yes, No, Unknown).

Valor vazio:

Normalizado para None.

Validação:

Não aplica nenhuma validação — ou seja, nunca gera ValidationError.

Isso significa que qualquer valor fornecido será convertido para True, False ou None.

from django.forms import Select
from django.db import models

class Exemplo(models.Model):
    status = models.NullBooleanField(
        widget=Select(
            choices=[
                ("", "Unknown"),  # valor nulo
                (True, "Yes"),    # verdadeiro
                (False, "No"),    # falso
            ]
        )
    )


# Outros campos

#### EmailField

É um campo especializado para endereços de e-mail.

Internamente, ele funciona como um CharField, mas com validação extra para garantir que o valor seja um e-mail válido.

Em Python, o valor armazenado é sempre uma string.

🔹 Comportamento padrão
Widget padrão:

Usa EmailInput em formulários, que é um campo de texto otimizado para entrada de e-mails (em HTML5, pode ativar validação nativa do navegador).

Valor vazio:

Depende do que você definiu em empty_value.

Por padrão, é uma string vazia ("").

Normalização:

O valor sempre é convertido para string antes de ser armazenado.

from django.db import models

class Usuario(models.Model):
    email = models.EmailField(
        max_length=320,
        unique=True,
        help_text="Informe um endereço de e-mail válido"
    )

#### UrlField

É um campo especializado para endereços de URL.

Internamente funciona como um CharField, mas com validação extra para garantir que o valor seja uma URL válida.

Em Python, o valor armazenado é sempre uma string.

🔹 Comportamento padrão
Widget padrão:

Usa URLInput, que é um campo de texto otimizado para entrada de URLs (em HTML5, pode ativar validação nativa do navegador).

Valor vazio:

Depende do que você definiu em empty_value.

Por padrão, é uma string vazia ("").

Normalização:

O valor sempre é convertido para string antes de ser armazenado.

🔹 Validação
O Django usa o URLValidator, que verifica se o valor fornecido corresponde ao formato de uma URL válida.

Mensagens de erro possíveis:

required → quando o campo é obrigatório e não foi preenchido.

invalid → quando o valor não corresponde a uma URL válida.

🔹 Argumentos opcionais
Além dos argumentos herdados de CharField (max_length, min_length, empty_value), o URLField possui um argumento extra:

assume_scheme

Define o esquema padrão (como http ou https) para URLs fornecidas sem esquema explícito.

Por padrão, é "https".

Exemplo:

Se assume_scheme="https" e o usuário digitar "example.com", o valor será normalizado para "https://example.com".


from django.db import models

class Site(models.Model):
    nome = models.CharField(max_length=100)
    url = models.URLField(
        max_length=200,
        assume_scheme="https",
        help_text="Informe a URL completa ou apenas o domínio"
    )

#### FileField

É um campo que permite upload de arquivos.

Internamente, o valor armazenado é um objeto UploadedFile, que encapsula:

O conteúdo do arquivo.

O nome do arquivo.

🔹 Comportamento padrão
Widget padrão:

Usa ClearableFileInput, que é um campo de upload com opção de limpar/remover o arquivo.

Valor vazio:

Normalizado para None.

Normalização:

Sempre retorna um objeto UploadedFile quando há arquivo válido.

🔹 Validação
O FileField pode validar se dados de arquivo não vazios foram vinculados ao formulário.

Mensagens de erro possíveis:

required → campo obrigatório não preenchido.

invalid → valor inválido.

missing → arquivo ausente.

empty → arquivo vazio (quando não permitido).

max_length → nome do arquivo excede o limite permitido.

🔹 Argumentos opcionais
max_length

Define o tamanho máximo permitido para o nome do arquivo (não o conteúdo).

Se excedido, gera erro com placeholders:

%(max)d → valor máximo permitido.

%(length)d → tamanho atual do nome.

allow_empty_file

Se True, permite que arquivos vazios sejam aceitos.

Se False (padrão), arquivos sem conteúdo são rejeitados.

🔹 Observação importante
Ao usar FileField em um formulário, é necessário vincular os dados do arquivo corretamente (via request.FILES).

Caso contrário, o campo não reconhecerá o upload.

from django.db import models

class Documento(models.Model):
    arquivo = models.FileField(
        upload_to="uploads/",
        max_length=100,
        allow_empty_file=False,
        help_text="Envie um arquivo válido (nome até 100 caracteres)"
    )


#### imageField


É um campo usado para upload de imagens em modelos e formulários.

Internamente, funciona como um FileField, mas com validações adicionais específicas para imagens.

O valor armazenado é um objeto UploadedFile, que contém:

O conteúdo do arquivo.

O nome do arquivo.

E, após validação, uma instância Pillow Image associada.

🔹 Comportamento padrão
Widget padrão:

Usa ClearableFileInput, permitindo enviar e limpar arquivos.

Valor vazio:

Normalizado para None.

Normalização:

Retorna um objeto UploadedFile com atributos extras relacionados à imagem.

🔹 Validação
O campo valida se dados de arquivo foram vinculados ao formulário.

Também usa FileExtensionValidator para verificar se a extensão do arquivo é suportada pelo Pillow (biblioteca de manipulação de imagens).

Mensagens de erro possíveis:

required → campo obrigatório não preenchido.

invalid → valor inválido.

missing → arquivo ausente.

empty → arquivo vazio.

invalid_image → arquivo não reconhecido como imagem válida.

🔹 Dependência do Pillow
O uso de ImageField exige que a biblioteca Pillow esteja instalada com suporte ao formato da imagem.

Se ocorrer erro de imagem corrompida, geralmente significa que o Pillow não reconhece o formato.

Solução: instalar a biblioteca correta para o formato desejado e reinstalar o Pillow.

🔹 Atributos adicionais após validação
Depois que o campo é limpo e validado, o objeto UploadedFile ganha um atributo .image, que é uma instância Pillow.

Com ela, é possível acessar:

width → largura da imagem.

height → altura da imagem.

format → formato da imagem (ex.: PNG, JPEG).

⚠️ Importante: o Pillow fecha o descritor de arquivo após a verificação.

Isso significa que métodos que acessam os dados brutos (getdata(), getpixel()) não funcionam diretamente.

Para acessar os dados, é necessário reabrir o arquivo com Image.open().

from django import forms
from django.core.files.uploadedfile import SimpleUploadedFile

class ImageForm(forms.Form):
    img = forms.ImageField()

file_data = {"img": SimpleUploadedFile("test.png", b"file data")}
form = ImageForm({}, file_data)

if form.is_valid():
    image_field = form.cleaned_data["img"]
    print(image_field.image.width)   # largura
    print(image_field.image.height)  # altura
    print(image_field.image.format)  # formato


