## Bibliotecas utilizadas
Para esta etapa do desenvolvimento da aplicação foram utilizadas duas bibliotecas do python, sendo elas psutil e pygame.
### psutil (python system and process utilities)
É uma biblioteca de plataforma cruzada para recuperar informações sobre os processos em execução e a utilização do sistema (CPU, memória, discos, rede, sensores) em Python. É útil principalmente para monitoramento de sistema, criação de perfil, limitação de recursos de processo e gerenciamento de processos em execução.
Mais informações sobre esta biblioteca pode ser encontrada em sua [documentação](https://psutil.readthedocs.io/en/latest/index.html).

### pygame
Pygame é um conjunto de módulos Python projetados para escrever videogames. Isso permite que se crie jogos completos e programas multimídia na linguagem python. Foi utilizada foi utilizada nesta aplicação para exibição das informações recuperadas do sistema.
Mais informações sobre esta biblioteca pode ser encontrada em sua [documentação](https://www.pygame.org/docs/index.html).

## Adicionando visualizações

[Código](https://github.com/franciscocamellon/PB_Arquitetura_Computadores_Sistemas_Redes/blob/484eed0dc0b8ec8b8e1f82174ae61b4a6bb38c18/TP03/main.py#L31)
## Barras associadas ao núcleo da CPU
![gif de exemplo de funcionamento](https://raw.githubusercontent.com/wiki/franciscocamellon/PB_Arquitetura_Computadores_Sistemas_Redes/gifs/tp03/cpu.gif)

[Código](https://github.com/franciscocamellon/PB_Arquitetura_Computadores_Sistemas_Redes/tree/master/TP03/src)

## Informação de nome/modelo da CPU (brand)
![gif de exemplo de funcionamento](https://raw.githubusercontent.com/wiki/franciscocamellon/PB_Arquitetura_Computadores_Sistemas_Redes/gifs/tp03/brand.png)

[Código](https://github.com/franciscocamellon/PB_Arquitetura_Computadores_Sistemas_Redes/blob/484eed0dc0b8ec8b8e1f82174ae61b4a6bb38c18/TP03/src/system.py#L63)

## Informação do tipo da arquitetura (arch)
![gif de exemplo de funcionamento](https://raw.githubusercontent.com/wiki/franciscocamellon/PB_Arquitetura_Computadores_Sistemas_Redes/gifs/tp03/arch.png)

[Código](https://github.com/franciscocamellon/PB_Arquitetura_Computadores_Sistemas_Redes/blob/484eed0dc0b8ec8b8e1f82174ae61b4a6bb38c18/TP03/src/system.py#L64)

## Informação da palavra do processador (bits)
![gif de exemplo de funcionamento](https://raw.githubusercontent.com/wiki/franciscocamellon/PB_Arquitetura_Computadores_Sistemas_Redes/gifs/tp03/bits.png)

[Código](https://github.com/franciscocamellon/PB_Arquitetura_Computadores_Sistemas_Redes/blob/484eed0dc0b8ec8b8e1f82174ae61b4a6bb38c18/TP03/src/system.py#L65)

## Informação sobre a frequência total e frequência de uso da CPU
![gif de exemplo de funcionamento](https://raw.githubusercontent.com/wiki/franciscocamellon/PB_Arquitetura_Computadores_Sistemas_Redes/gifs/tp03/freq.png)

[Código](https://github.com/franciscocamellon/PB_Arquitetura_Computadores_Sistemas_Redes/blob/484eed0dc0b8ec8b8e1f82174ae61b4a6bb38c18/TP03/src/system.py#L66)

## Informação do número total de núcleos (núcleo físico) e threads (núcleo lógico)
![gif de exemplo de funcionamento](https://raw.githubusercontent.com/wiki/franciscocamellon/PB_Arquitetura_Computadores_Sistemas_Redes/gifs/tp03/core.png)

[Código](https://github.com/franciscocamellon/PB_Arquitetura_Computadores_Sistemas_Redes/blob/484eed0dc0b8ec8b8e1f82174ae61b4a6bb38c18/TP03/src/system.py#L75)
