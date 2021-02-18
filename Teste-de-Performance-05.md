# Entregável deste Teste de Performance

## Bibliotecas utilizadas
Para esta etapa do desenvolvimento da aplicação foram utilizadas duas bibliotecas do python, sendo elas psutil e pygame.
### psutil (python system and process utilities)
É uma biblioteca de plataforma cruzada para recuperar informações sobre os processos em execução e a utilização do sistema (CPU, memória, discos, rede, sensores) em Python. É útil principalmente para monitoramento de sistema, criação de perfil, limitação de recursos de processo e gerenciamento de processos em execução.
Mais informações sobre esta biblioteca pode ser encontrada em sua [documentação](https://psutil.readthedocs.io/en/latest/index.html).

### pygame
Pygame é um conjunto de módulos Python projetados para escrever videogames. Isso permite que se crie jogos completos e programas multimídia na linguagem python. Foi utilizada foi utilizada nesta aplicação para exibição das informações recuperadas do sistema.
Mais informações sobre esta biblioteca pode ser encontrada em sua [documentação](https://docs.python.org/pt-br/3/library/sched.html).

### sched
O módulo sched define uma classe que implementa um planejador de evento de propósito genérico. Foi utilizada aqui para agendar a chamada de métodos e medir o tempo de execução dos mesmos. Mais informações sobre esta biblioteca pode ser encontrada em sua [documentação](https://www.pygame.org/docs/index.html).

## Utilizando o módulo ‘sched’
![gif de exemplo de funcionamento](https://raw.githubusercontent.com/wiki/franciscocamellon/PB_Arquitetura_Computadores_Sistemas_Redes/gifs/tp05/scheduler.gif)

[Código](https://github.com/franciscocamellon/PB_Arquitetura_Computadores_Sistemas_Redes/blob/484eed0dc0b8ec8b8e1f82174ae61b4a6bb38c18/TP05/src/system.py#L143)

## Medindo o tempo total por chamada
![gif de exemplo de funcionamento](https://raw.githubusercontent.com/wiki/franciscocamellon/PB_Arquitetura_Computadores_Sistemas_Redes/gifs/tp05/scheduler.gif)

[Código](https://github.com/franciscocamellon/PB_Arquitetura_Computadores_Sistemas_Redes/blob/484eed0dc0b8ec8b8e1f82174ae61b4a6bb38c18/TP05/src/system.py#L143)

## Comparação entre os tempos obtidos
![gif de exemplo de funcionamento](https://raw.githubusercontent.com/wiki/franciscocamellon/PB_Arquitetura_Computadores_Sistemas_Redes/gifs/tp05/memoria.gif)

[Código](https://github.com/franciscocamellon/PB_Arquitetura_Computadores_Sistemas_Redes/tree/master/tp05/src)