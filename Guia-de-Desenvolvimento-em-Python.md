# Guia de Desenvolvimento em Python

Este pequeno guia mostra como instalar o software Anaconda e como criar e gerenciar ambientes de desenvolvimento da linguagem.

## Instalação do Anaconda

O Python é um linguagem de programação e pode ser obtido de diversas formas. É possível instalá-lo em diferentes sistemas operacionais, através dos sistemas de gerenciamento de pacotes ou através de distribuições. Neste guia, será utilizando o pacote Anaconda, que é o pacote mais popular de distribuição da linguagem.

Para instalar o Anaconda, [baixe o arquivo de instalação](https://www.anaconda.com/distribution/#download-section) para a sua máquina local (não será necessário ter acesso root da máquina). Selecione o seu sistema operacional (Windows/Linux/Mac OS) e clique no botão Download. Para o sistema operacional Linux, não há instalador gráfico, portanto a instalação é feita através da linha de comando. Além disso, recomenda-se a instalação da versão 3.X da linguagem. Se você precisar da versão mais antiga (2.X), ainda sim será possível instalar a versão 3.X.

![Download Anaconda](https://github.com/CGCT-CPTEC-DIMNT/cgct-cptec-dimnt/raw/main/wiki/img/download_anaconda.png)

Figura 1 - Seleção e download do pacote Anaconda 3.7.

No seu computador, abra um terminal e navegue até o diretório em que o pacote foi baixado. Dê permissão de execução do arquivo:

```
chmod +x Anaconda3-2019.03-Linux-x86_64.sh
```

E a seguir, execute-o:

```
./Anaconda3-2019.03-Linux-x86_64.sh
```

O instalador do pacote irá abrir uma página (no próprio terminal) com o arquivo de licença de uso, que deve ser aceito (digite `yes` ao final):

```
./Anaconda3-2019.03-Linux-x86_64.sh

Welcome to Anaconda3 2019.03

In order to continue the installation process, please review the license
agreement.
Please, press ENTER to continue
>>> 
```

Para instalar o pacote no local padrão (no seu HOME), verifique antes se você possui espaço suficiente (a instalação padrão e a configuração dos ambientes de desenvolvimento, podem ultrapassar facilmente 5GB!). O instalador irá sugerir o caminho `$HOME/anaconda3`. Se você quiser instalar em outro caminho, basta digitar no prompt de comando.

Ao final da instalação, será perguntado se o usuário deseja que o instalador inicialize o anaconda. Digite `yes`. Dessa forma, não será necessário digitar `conda init` quando você quiser utilizar o Python da distribuição Anaconda.

```
Do you wish the installer to initialize Anaconda3
by running conda init? [yes|no]
[no] >>> 
```

Antes de prosseguir com a configuração dos ambientes de desenvolvimento, tenha em mente que o Python estará disponível na sua máquina a partir de duas formas diferentes:

1. A partir do pacote Anaconda que você acabou de instalar; 
2. A partir da instalação local (este é o Python que vem junto com o seu Linux). A partir da instalação do Anaconda, e se você digitou `yes` para a última pergunta (ie., se você permitiu que o instalador inicializasse o Anaconda), logo o Python padrão é proveniente do Anaconda.

## Comandos básicos do Conda

O conda é o programa básico do Anaconda. É a partir dele que são gerenciados os pacotes e é feita a configuração dos ambientes de desenvolvimento. Uma lista compreensível de comandos pode ser obtida em [Getting started with conda](https://docs.conda.io/projects/conda/en/latest/user-guide/getting-started.html).

### Verificação da versão do conda

```
conda --version
```

### Atualização do conda (gerenciador de pacotes)

```
conda update conda
```

### Listagem dos pacotes instalados

```
conda list
```

### Listagem dos ambientes de desenvolvimento

```
conda info --envs
```

### Criação de um ambiente de desenvolvimento

```
conda create --name NOME
```

### Ativando um ambiente de desenvolvimento

```
conda activate NOME
```

### Instalando um pacote

```
conda install PACOTE
```

## Ambientes de Desenvolvimento

O Python é uma linguagem de programação que está se expandindo rapidamente e possui algumas versões disponíveis (2.X e 3.X). A diferença entre elas é substancial e a sua manutenção se deve ao fato de que muitos desenvolvedores precisam adaptar seus programas para as novas características da linguagem. Além disso, diversos pacotes são adicionados à linguagem o que pode fazer com que as versões destes pacotes não conversem muito bem entre si. Para ajudar a resolver esse problema, é recomendável que o usuário crie ambientes de desenvolvimento separados para tarefas específicas que deseja realizar.

No exemplo a seguir, será criado um ambiente de desenvolvimento com o nome `PyDev` (você pode escolher o nome que quiser, mas escolha um nome que reflita o desenvolvimento que você deseja fazer). Dentro deste ambiente, serão instalados os seguintes pacotes:

* xarray
* esmpy
* cartopy 
* jupyterlab
* dask
* netCDF4
* joblib
* six
* rasterio 
* geopandas
* pillow 
* scikit-image
* sympy

Para instalar estes pacotes, crie primeiro o ambiente de desenvolvimento `PyDev`:

```
conda create --name PyDev
```

Ative o ambiente criado `PyDev` criado:

```
conda activate PyDev
```

## Instalação de Pacotes

Instale os pacotes da Seção 3 utilizando os comando abaixo:

```
conda install -c anaconda xarray
conda install -c conda-forge esmpy
conda install -c conda-forge cartopy
conda install -c conda-forge jupyterlab
conda install -c conda-forge dask
conda install -c conda-forge netCDF4
conda install -c conda-forge joblib
conda install -c conda-forge six
conda install -c conda-forge rasterio
conda install -c conda-forge geopandas
conda install -c conda-forge pillow
conda install -c conda-forge scikit-image
conda install -c anaconda sympy
```

**Observação:** As instruções `-c anaconda` e `-c conda-forge` representam os canais (repositórios) de onde os pacotes serão obtidos.

Com a instalação de cada pacote, você irá notar que outros pacotes também serão instalados, pois são dependências dos pacotes escolhidos.

## Utilização dos pacotes

Veja na lista abaixo alguns Jupyter notebooks mostrando como utilizar alguns dos pacotes do Python.

* Xarray: "https://projetos.cptec.inpe.br/attachments/download/5255/tutorial_xarray-05_04_2019.pdf":https://projetos.cptec.inpe.br/attachments/download/5255/tutorial_xarray-05_04_2019.pdf

## Utilização do Jupyter na máquina Ilopolis

O Jupyter notebook é uma aplicação web que permite aos usuários acessar prompts iterativos do Python, terminais remotos dentre outras funcionalidades. Nesta seção é mostrado como acessar o Jupyter a partir da máquina Ilopolis do CPTEC.

**Observação:** Para ter acesso à máquina Ilopolis, será necessário ter acesso VPN para as máquinas virtuais do centro (máquinas de pesquisa). A VPN para acesso às máquinas virtuais é diferente da VPN para acesso aos supercomputadores. Se o usuário não possui a VPN às máquinas virtuais, será necessário solicitar o acesso por meio do Helpdesk do centro.

### Conexão VPN

O Jupyter instalado na máquina Ilopolis está disponível para uso a partir do endereço http://ilopolis.cptec.inpe.br. Se o usuário não estiver com uma conexão VPN ativa para as máquinas virtuais do CPTEC (máquinas de pesquisa), não será possível acessar esse endereço. Para poder acessar o host da máquina Ilopolis pelo seu navegador de internet, o usuário deverá primeiro ativar a sua conexão VPN.

![VPN](https://github.com/CGCT-CPTEC-DIMNT/cgct-cptec-dimnt/raw/main/wiki/img/ScreenShot2020-08-19at09.09.24.png)

Figura 1 - Iniciando a conexão VPN para as máquinas virtuais do CPTEC.

### Acessando o Jupyter pela máquina Ilopolis

Com uma conexão VPN ativa para as máquinas virtuais do CPTEC, para acessar o Jupyter da máquina Ilopolis, basta abrir o navegador de sua preferência (recomenda-se o Google Chrome ou o Mozilla Firefox) e digitar o seguinte endereço: http://ilopolis.cptec.inpe.br.

*Observação:* O navegador que o usuário deverá utilizar para acessar o Jupyter, é o navegador que está instalado na máquina local (ie., o computador do usuário).

![Acesso Jupyter](https://github.com/CGCT-CPTEC-DIMNT/cgct-cptec-dimnt/raw/main/wiki/img/ScreenShot2020-08-19at09.09.56.png)

Figura 2 - Acessando o Jupyter a partir da máquina Ilopolis.

### Elementos básicos da interface do Jupyter

Uma das grandes vantagens de poder acessar o Jupyter a partir da máquina Ilopolis do CPTEC, é poder acessar os dados que estão armazenados no NetAPP. O NetApp está acessível a partir da Tupã ou a partir das máquinas virtuais (máquinas de pesquisa) pelo caminho `/dados/<grupo>`, onde `<grupo>` é o grupo de trabalho do usuário (eg., das, ensemble etc). Além disso, o Jupyter fornece também um terminal para acessar os arquivos e diretório que estão em outras partes e/ou acessível a partir da máquina Ilopolis.

Ao acessar o endereço http://ilopolis.cptec.inpe.br, o usuário será direcionado para a tela de login do sistema. Para logar, basta usar o mesmo login e senha de acesso às máquinas virtuais (em geral, o mesmo login e senha da Tupã).

![Tela login](https://github.com/CGCT-CPTEC-DIMNT/cgct-cptec-dimnt/raw/main/wiki/img/ScreenShot2020-08-19at09.13.49.png)

Figura 3 - Tela de login do Jupyter instalado na máquina Ilopolis.

Após logar no Jupyter, o usuário encontrará o navegador de arquivos do Jupyter a partir do qual poderá manipular seus arquivos e diretórios, além de abrir prompts iterativos do Python (e outras linguagem de programação), além de acessar o terminal da máquina Ilopolis.

![Navegador de arquivos](https://github.com/CGCT-CPTEC-DIMNT/cgct-cptec-dimnt/raw/main/wiki/img/ScreenShot2020-08-19at09.14.00.png)

Figura 4 - Navegador de arquivos do Jupyter.


Por padrão, o Jupyter irá apenas ler o seu diretório `$HOME`. Isto significa que, a princípio, os arquivos que estiverem no `/dados` não poderão ser diretamente acessados pela interface do Jupyter. Na interface principal do Juyter, observe as abas `Files`, `Running`, `Clusters`, `Conda`. Na aba `Files`, que é a aba corrente, são mostrados os arquivos e diretórios do $HOME do usuário. Na aba `Running` são mostrados os terminais e seções iterativas em execução. Nesta aba, o usuário deverá encerrar as seções que não estiver mais utilizando. Para isso, bastará clicar no botão `Shutdown` ao lado de cada seção listada e que esteja em execução.

Para abrir uma seção iterativa do Python, na aba `Files`, o usuário deverá apontar o mouse para o botão `New` e em seguida escolher o kernel que deseja executar. No Jupyter, o kernel representa uma seção de uma determinada linguagem (eg. Python e R) com um conjunto de pacotes pré configurados. Por exemplo, o kernel `DASSCANPLOT` representa uma seção do Python com uma versão específica e um conjunto de pacotes específicos para a utilização do software SCANPLOT. Ao clicar no kernel `DASSCANPLOT`, uma nova aba no navegador do usuário será aberta com uma seção iterativa do Python pronta para uso.

![Kernel Jupyter](https://github.com/CGCT-CPTEC-DIMNT/cgct-cptec-dimnt/raw/main/wiki/img/ScreenShot2020-08-19at09.14.40.png)

Figura 5 - Abrindo o kernel DASSCANPLOT para uso no Jupyter.

Dentro de um notebook do Jupyter, independentemente da linguagem e do kernel utilizado, os comandos são inseridos e executados quando o usuário digitar a combinação de teclas `<SHIFT>+<ENTER>` ou por meio do botão `Run` na barra de ferramentas.

![Seção iterativa](https://github.com/CGCT-CPTEC-DIMNT/cgct-cptec-dimnt/raw/main/wiki/img/ScreenShot2020-08-19at%2009.14.55.png)

Figura 6 - Seção iterativa do Python com o kernel DASSCANPLOT no Jupyter.

Para a utilização do Python, embora o kernel DASSCANPLOT contenha um ambiente pré configurado, é necsssário que o usuário carregue os pacotes que deseja utilizar. Veja no exemplo a seguir a utilização do kernel `DASSCANPLOT` com o carregamento do pacote `numpy`.

![Utilização kernel](https://github.com/CGCT-CPTEC-DIMNT/cgct-cptec-dimnt/raw/main/wiki/img/ScreenShot2020-08-19at09.16.32.png)

Figura 7 - Utilização do kernel `DASSCANPLOT` no ambiente Jupyter e a utilização dos pacotes do kernel.

No Jupyter, as seções com os notebooks criados podem ser salvos em disco e reutilizados depois. Para isso, basta clicar no botão `File` e depois em `Save as...`. Digite um nome (eg., `meu_primeiro_notebook`) e em seguida, clique no botão `Save`. Independente da linguagem e do kernel, os notebooks do Jupyter são salvos em disco com a extensão `*.ipynb`. Diferentemente de arquivos fonte com a extensão `*.py`, os arquivos `*.ipynb` não podem ser diretamente executados fora do Jupyter (é possível converter arquivos `*.ipynb` em arquivos fonte `*.py`).

![Salvando notebook](https://github.com/CGCT-CPTEC-DIMNT/cgct-cptec-dimnt/raw/main/wiki/img/ScreenShot2020-08-19at10.15.36.png)

Figura 8 - Salvando um notebook do Jupyter em disco.

Com o notebook salvo em disco, volte para a aba `Files` (lembre-se que esta aba estará aberta em uma outra aba no seu navegador). Localize o arquivo `meu_primero_notebook.ipynb` e verifique o seu status como `running`.

![Localizando notebook](https://github.com/CGCT-CPTEC-DIMNT/cgct-cptec-dimnt/raw/main/wiki/img/ScreenShot2020-08-19at10.15.46.png)

Figura 9 - Localizando o notebook salvo na interface do Jupyter.

Para abrir e trabalhar em um terminal a partir do Jupyter, o usuário poderá realizar os mesmos procedimentos para abrir uma seção de notebook do Jupyter, mas selecionando a opção `Terminal`.

![Abrindo seção](https://github.com/CGCT-CPTEC-DIMNT/cgct-cptec-dimnt/raw/main/wiki/img/ScreenShot2020-08-19at09.16.43.png)

Figura 10 - Abrindo uma seção de terminal a partir do Jupyter.

Dentro do Jupyter, e de forma semelhante ao notebook, o terminal também será aberto em uma nova aba do navegador do usuário. Ressalta-se que o terminal possuirá uma seção ativa da máquina Ilopolis e não da máquina local do usuário.

![Seção do terminal](https://github.com/CGCT-CPTEC-DIMNT/cgct-cptec-dimnt/raw/main/wiki/img/ScreenShot2020-08-19at10.44.59.png)

Figura 11 - Seção do terminal aberta a partir da interface do Jupyter.

Se o usuário já tiver encerrado suas atividades e já tiver salvo as suas últimas modificações (para isso, basta voltar para o notebook aberto e clicar em `File` e depois em `Save and Checkpoint`), basta fechar a aba do seu navegador que contém o notebook e em seguida, voltar para a aba `Running` da interface de Jupyter. Observe que nesta aba estarão listados as seções de terminais e notebooks em execução, os quais o usuário poderá encerrar clicando no botão `Shutdown`.

![Encerrando seções](https://github.com/CGCT-CPTEC-DIMNT/cgct-cptec-dimnt/raw/main/wiki/img/ScreenShot2020-08-19at10.27.45.png)

Figura 12 - Encerrando as seções de notebooks e terminais aberta a partir do Jupyter.

--- 

**Contribuição:**

* Carlos Frederico Bastarz [(carlos.bastarz@inpe.br)](mailto:carlos.bastarz@inpe.br)