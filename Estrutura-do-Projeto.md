Esta seção é destinada a explicar como o projeto EGGTol: Error Generator for Geometric Tolerancing está estruturado.

Assim como a maioria dos projetos em programação, este software está organizado por meio de pastas e subpastas. Caso você tenha clonado/baixado o projeto através do Na raiz do projeto, são notáveis a presença de 7 pastas principais e 5 arquivos.

As pastas encontradas são:

**/.git**: É a pasta que contém as informações sobre o controle de versionamento do projeto. Este controle é realizado por um software conhecido como Git. Normalmente, esta pasta se encontra oculta.

**/env**: É a pasta que contém o Environment Python no qual o software funciona. Um Environment, também chamado de Virtual Environment, é basicamente um pequeno conjunto de programas e bibliotecas cuja função é permitir que o código do projeto funcione sem a necessidade de obrigar o cliente (usuário) a instalar todas as bibliotecas, dependências e o próprio interpretador python.exe. Nesta pasta, o interpretador python.exe já está presente juntamente com as bibliotecas gráficas, 3D e numéricas que o software precisa para funcionar.

**/examples**: É a pasta que contém alguns arquivos .igs (IGES) de exemplo que já são suportados pelo software. Os exemplos são constituídos de figuras geométricas simples que foram desenhadas através de softwares CAD e exportadas para o formato IGES.

**/icons**: É a pasta que contém os ícones utilizados pelo software. Os ícones podem estar presentes em uma variedade de formatos de arquivos, sendo que a maioria deles encontram-se no formato .SVG (Scalable Vector Graphics), que é um formato que permite a especificação de ícones e figuras de forma vetorial, isto é, de forma que a figura fique com um tamanho de arquivo bem reduzido e que permita a ampliação da figura sem perda de qualidade.

**/image**: É a pasta que contém algumas imagens que são exibidas no software. Basicamente, abriga duas imagens importantes: a imagem splash.png, que é o logo do software, e a imagem interface.png, que é uma captura de tela do software destinada a ser colocada na página do projeto no Github.

**/src**: É a pasta que contém todo o código fonte do software, escrito na linguagem Python. Essa pasta abriga algumas subpastas. Cada subpasta é conhecida como Package, e cada Package tem seu próprio conjunto de arquivos Python (.py), conhecidos como Módulos. Cada Módulo, ou seja, cada arquivo Python pode ter seu próprio código, ou então, a declaração de nomes, classes e funções que podem ser importadas por outros módulos dependendo da necessidade.

**/tmp**: É uma pasta temporária, gerada pelo próprio software após o mesmo ter executado uma discretização. Esta pasta é necessária (por enquanto), pois abriga as informações das coordenadas dos pontos gerados cada vez que uma discretização parametrizada é realizada.

Além disso, juntamente com as pastas, há a presença de alguns arquivos. São eles:

**/.gitignore**: É um arquivo utilizado pelo próprio controle de versionamento do Git. Esse arquivo especifica quais são os tipos de arquivos que são ignorados/desconsiderados durante o envio de uma versão (commit) do software ao Github.

**/AUTHORS.md**: É um arquivo Markdown que descreve os autores do projeto.

**/INSTALL.md**: É um arquivo Markdown que descreve as instruções de instalação do software, a nível de desenvolvedor.

**/LICENSE**: É um arquivo que contém a licença de software utilizada neste projeto. No momento da edição deste documento, a licença de software utilizada é a LGPL-3.0 (GNU Lesser General Public License, version 3).

**/README.md**: É um arquivo Markdown que contém o texto que será exibido na página inicial do projeto no Github. Este documento basicamente contém um resumo e uma descrição do software.