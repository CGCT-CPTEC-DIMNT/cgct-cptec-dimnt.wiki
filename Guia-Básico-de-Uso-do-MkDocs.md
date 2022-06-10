# Guia Básico de Uso do MkDocs

O `mkdocs` é um programa escrito para a documentação de códigos e projetos. O [manual de uso do SCANPLOT](https://cfbastarz.github.io/SCANPLOT/) foi escrito com esse software. A vantagem da utilização do `mkdocs`, é não precisar programar uma página que apresente a documentação, mas simplesmente escrevê-la. A linguagem utilizada pelo `mkdocs` é a Markdown, a mesma utilizada pelo GitHub para a escrita de arquivos README.md, pull-requests, páginas Wikis etc.

## Instalação

Considerando que a [distribuição Anaconda do Python](https://www.anaconda.com/) está instalada na máquina, crie um ambiente para uso do `mkdocs` com o comando:
```
conda create -n mkdocs
```

Em seguida, ative o ambiente criado:
```
conda activate mkdocs
```

Dentro do ambiente criado, instale os pacotes necessários com os seguintes comandos:
```
conda install -c conda-forge mkdocs
pip install mkdocs-material 
pip install mkdocs-video
pip install mkdocs-pdf-export-plugin
pip install mkdocs-jupyter
```
Com isso, o `mkdocs` já pode ser utilizado.

## Uso

Para criar um template da documentação:

```
mkdocs new NomeProjeto
```

Para visualizar o template da documentação, entre no diretório `NomeProjeto` e digite:

```
mkdocs serve
```

E acesse o endereço `http://127.0.0.1:8000/`.

Todas as modificações feitas nos arquivos do template, são automaticamente atualizadas na página. 

--- 

**Contribuição:**

* Carlos Frederico Bastarz [(carlos.bastarz@inpe.br)](mailto:carlos.bastarz@inpe.br)