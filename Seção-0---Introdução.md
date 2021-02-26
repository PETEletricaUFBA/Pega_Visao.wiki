# Instalação do Python e bibliotecas

## Instalando Python no Arch Linux (usando pacman)

Para instalar o Python no Arch Linux, basta usar o gerenciador de pacotes nativo que disponibiliza o Python, constantemente atualizada pela comunidade.

` # pacman -Syu python `

O # indica que o comando precisa ser usado com privilégios de root ou sudo.

## Instalando OpenCV usando pip

Para instalar o OpenCV instalaremos através da biblioteca Caer usando o pip, gerenciador de pacotes do python, basta ter o Python instalado e atualizado.

Para isso você irá usar o terminal do computador para usar o pip.

` $ pip install --upgrade caer `

Facultativamente você pode instalar apenas o OpenCv sem as bibliotecas complementares do caer, mas não recomendamos, pois o Caer possui o OpenCV e suas dependências já embutido, entre outras funcionalidades que possam vir a ser util em outros projetos.

<!--- Python é uma linguagem de programação com muitas aplicações devido as bibliotecas criadas pela comunidade. Para instalar Python entre no link, Download Python | Python.org, sempre instale a versão mais recente do programa.
Para instalar as bibliotecas no seu computador existem dois modos, instalar usando o terminal ou instalar colocando as pastas da biblioteca no mesmo domínio dos seus códigos.  

No primeiro modo você deve abrir seu terminal(CMD), digitar no terminal o comando “pip install opencv-contrib-python”, use também “pip install caer” para funções nas partes avançadas. Caso ocorra um erro no uso do comando pip, vá até Sistema>Propriedade dos Sistema>Variáveis de Ambiente e coloque em variáveis para o usuário uma nova variável com o nome “pip” com valor “C:Users/[nome_do_ usuário]/AppData/Local/Programs/Python/[nome_da_pasta_python]/Scripts”. Você pode achar essa pasta “Scripts” e copiar o local e colar no valor da variável. --->

## Editores de Texto
VScode 
Vim
Atom


No segundo caso basta apenas baixar a biblioteca com uma pasta zip e extrair essa pasta para a mesma pasta do seus códigos, mas saiba que as importações só funcionaram nesta pasta.

[Pagina Inicial](https://github.com/PETEletricaUFBA/Pega_Visao/wiki)