# Guia Básico de Uso do Git

Instruções rápidas de utilização do `git` pela linha de comando. Antes de usar, é necessário instalar o programa `git` no seu computador (no Ubuntu, faça `sudo apt install git`). Alternativamente, pode-se instalar também o [programa de linha de comando do GitHub](https://cli.github.com/) `gh`.

## Clonar um repositório
```
git clone https://github.com/usuario/nome_do_repositorio.git
```
ou
```
git clone git@github.com:usuario/nome_do_repositorio.git
```
ou
```
gh repo clone usuario/nome_do_repositorio
```

## Fazer um commit na cópia local do repositório
```
git add arquivo_modificado.foo outro_arquivo_modificado.bar
git commit -m "Mensagem de commit"
```

## Fazer o push (entrega) para o repositório remoto
```
git push
```

## Atualizar a cópia local do repositório com modificações do repositório remoto
```
git pull
```

## Visualizar os branchs dentro do repositório local
```
git branch -a
```

## Alternar entre os branchs dentro do repositório local
```
git checkout nome_do_branch
```

## Criar um novo branch dentro do repositório local
```
git checkout -b nome_do_novo_branch
```
--- 

**Contribuição:**

* Carlos Frederico Bastarz [(carlos.bastarz@inpe.br)](mailto:carlos.bastarz@inpe.br)