# Codigos
## Movimentação Básica
### TravarMotor
#### TravarMotor serve para destravar ou travar algum motor especifico em true o motor estará travado em false o motor estará destravado.
```sh
TravarMotor("Nome do motor", boleano)
```
### Motor
#### Motor aplica uma força e velocidade ao motor em especifico.
```sh
Motor("Nome motor" força)
```
### Enquanto
#### Enquanto serve como um while.
```sh
Enquanto(variavel) farei {
}
```
### Esperar
#### Esperar o program espera o tempo inserido em ms(milisegundos).
```sh
Esperar(1000)
```
### se, senao, senao se
#### se é basicamente if e else sendo (se, if), (senao, else), (senao se, else if)
```sh
se (variavel) {
}
```
## Texto
### CarimbarMensagens
#### Tarefa que ativa/desativa o "carimbo" de horário em mensagens impressas pelo *booleano* informado no primeiro parâmetro.
```sh
CarimbarMensagens( variavel )
```
### Concatenar
#### Tarefa que junta dois textos diferentes em apenas um texto.
```sh
Concatenar( variavel1 , variavel2 )
```
### VirarTexto
#### Transforma o *número* no primeiro parâmetro em *texto*.
```sh
VirarTexto( variavel1 )
```
## Texto:Console
### AbrirConsole
#### Tarefa que quando executada abre o painel de console.
```sh
AbrirConsole()
```
### Escrever
#### Tarefa que define o conteúdo no console para o *texto* informado no primeiro parâmetro.
```sh
Escrever( var1 )
```
### EscreverLinha
#### Tarefa que adiciona uma linha no console com o *texto* informado no primeiro parâmetro.
```sh
EscreverLinha( var1 )
```
### LimparConsole
#### Tarefa que quando executada limpa o painel de console.
```sh
LimparConsole()
```
## Texto:Registro
### LimparRegistro
#### Tarefa que quando executada limpa o arquivo de registro.
```sh
LimparRegistro()
```
### Registrar
#### Tarefa que define o conteúdo no arquivo de registro para o *texto* informado no primeiro parâmetro.
```sh
Registrar( var1 )
```
### RegistrarLinha
#### Tarefa que adiciona uma linha no arquivo de registro com o *texto* informado no primeiro parâmetro.
```sh
RegistrarLinha( var1 )
```
## Tempo
### CarimboHora
#### Retorna um *número* que representa o valor em segundos que se passaram desde 01/01/1970. Pode ser usado para criar contagem temporal.
```sh
CarimboHora()
```
### CarimboMilissegundo
#### Retorna um número que representa o valor em milissegundos que se passaram desde 01/01/1970. Pode ser usado para criar contagem temporal.
```sh
CarimboMilissegundo()
```
### Esperar
#### Tarefa que pausa a execução do programa e espera um determinado tempo para voltar, representado pelo *número* no primeiro parâmetro em milissegundos.
```sh
Esperar( var1 )
```
### Pausa
#### Tarefa que pausa a execução do programa e espera um determinado tempo para voltar, representado pelo *número* no primeiro parâmetro em milissegundos.
```sh
Pausa( var1 )
```
## Som
### EstaTocando
#### Retorna um *booleano* que representa o estado de funcionamento do componente buzzer de nome informado pelo *texto* no primeiro parâmetro.
```sh
EstaTocando( var1 )
```
### PararSom
#### Tarefa que para o som do componente buzzer de nome informado pelo *texto* no primeiro parâmetro.
```sh
PararSom( var1 )
```
### TocarFrequencia
#### Tarefa que toca uma frequência em hertz informada pelo *número* no segundo parâmetro no componente buzzer de nome informado pelo *texto* no primeiro parâmetro.
```sh
TocarFrequencia( var1 , var2 )
```
### TocarNota
#### Tarefa que toca uma nota musical informada pelo *texto* no segundo parâmetro no componente buzzer de nome informado pelo *texto* no primeiro parâmetro.
```sh
TocarNota( var1 , var2 )
```
## Pincel
### ApagarCaneta
#### Tarefa que apaga o que foi escrito pelo componente de caneta 3D de nome informado pelo *texto* no primeiro parâmetro.
```sh
ApagarCaneta( var1 )
```
### DesligarCaneta
#### Tarefa que desliga o componente de caneta 3D de nome informado pelo *texto* no primeiro parâmetro.
```sh
DesligarCaneta( var1 )
```
### LigarCaneta
#### LigarCaneta( var1 , var2 , var3 , var4 )
```sh
LigarCaneta("Nome do meu Componente", 0, 0, 0)
```
## Numero
### Aleatorio
#### Retorna um *número* aleatório (inteiro ou decimal) entre ou igual ao *número* informado no primeiro parâmetro e o *número* informado no segundo parâmetro.
```sh
Aleatorio( var1 , var2 )
```
### VirarBooleano
#### Transforma o *número* no primeiro parâmetro em *booleano*.
```sh
VirarBooleano( var1 )
```
### VirarNumero
#### Transforma o *texto* no primeiro parâmetro em *número*.
```sh
VirarNumero( var1 )
```
## Numero:abançado
### Mapeamento
#### Retorna um *número* que representa o mapeamento do *número* informado no primeiro parâmetro, dentro dos limites definidos pelo *número* informado no segundo parâmetro e o *número* informado no terceiro parâmetro, em um novo limite: Aquele do *número* informado no quarto parâmetro e o do *número* informado no quinto parâmetro.
```sh
Mapeamento( var1 , var2 , var3 , var4 , var5 )
```
## Numero:trigonometria
### ArcoCosseno
#### Retorna um *número* que representa o valor do arco-cosseno do *número* informado no primeiro parâmetro.
```sh
ArcoCosseno( var1 )
```
### ArcoSeno
#### Retorna um *número* que representa o valor do arco-seno do *número* informado no primeiro parâmetro.
```sh
ArcoSeno( var1 )
``` 
### ArcoTangente
#### Retorna um *número* que representa o valor da arco-tangente do *número* informado no primeiro parâmetro.
```sh
ArcoTangente( var1 )
```
### Cosseno
#### Retorna um *número* que representa o valor do cosseno do *número* informado no primeiro parâmetro.
```sh
Cosseno( var1 )
```
### Seno
#### Retorna um *número* que representa o valor do seno do *número* informado no primeiro parâmetro.
```sh
Seno( var1 )
```
### Tangente
#### Retorna um *número* que representa o valor da tangente do *número* informado no primeiro parâmetro.
```sh
Tangente( var1 )
```
## Logica
### Interromper
#### Interrompe a execução de uma repetição.
```sh
Interromper()
```
## Led
### DesligarLuz
#### Tarefa que desliga o componente de luz de nome informado pelo *texto* no primeiro parâmetro.
```sh
DesligarLuz( var1 )
```
### LigarLuz
#### Tarefa que liga o componente de luz de nome informado pelo *texto* no primeiro parâmetro, nas cores vermelho, verde e azul passadas respectivamente pelos *números* no segundo, terceiro e quarto parâmetros.
```sh
LigarLuz( var1 , var2 , var3 , var4 )
```
## Leitura:Cor
### Colorido
#### Retorna um *booleano* que representa se a cor lida pelo sensor de cor de nome informado pelo *texto* no primeiro parâmetro é diferente de preto.
```sh
Colorido( var1 )
```
### Cor
#### Retorna um *texto* que representa o nome da cor lida pelo sensor de cor de nome informado pelo *texto* no primeiro parâmetro.
```sh
Cor( var1 )
```
## Leitura:Luz
### Luminosidade
#### Retorna um *número* que representa a intensidade de luz lida pelo sensor de cor de nome informado pelo *texto* no primeiro parâmetro.
```sh
Luminosidade( var1 )
```
### Luz
#### Retorna um *número* que representa a intensidade de luz lida pelo sensor de cor de nome informado pelo *texto* no primeiro parâmetro.
```sh
Luz( var1 )
```
## Leitura:robo
### Bussola
#### Retorna um *número* que representa a direção (ângulo) em relação ao norte do controlador do robô.
```sh
Bussola()
```
### Direcao
#### Retorna um *número* que representa a direção (ângulo) em relação ao norte do controlador do robô.
```sh
Direcao()
```
### Inclinacao
#### Retorna um *número* que representa a inclinação atual do controlador do robô.
```sh
Inclinacao()
```
### Velocidade
#### Retorna um *número* que representa a velocidade percebida pelo controlador do robô.
```sh
Velocidade()
```
## Leitura:Toque
### Toque
#### Retorna um *booleano* que representa o valor do sensor de toque de nome informado pelo *texto* no primeiro parâmetro.
```sh
Toque( var1 )
```
## Leitura:Ultra
### TemAlgo
#### Retorna um *booleano* que representa se o valor lido pelo sensor ultrassônico de nome informado pelo *texto* no primeiro parâmetro é maior que 0.
```sh
TemAlgo( var1 )
```
### Ultra
#### Retorna um *número* que representa o distância lida pelo sensor ultrassônico de nome informado pelo *texto* no primeiro parâmetro.
```sh
Ultra( var1 )
```
### Ultrassonico
#### Retorna um *número* que representa o distância lida pelo sensor ultrassônico de nome informado pelo *texto* no primeiro parâmetro.
```sh
Ultrassonico( var1 )
```
### UltraVeAlgo
#### Retorna um *booleano* que representa se o valor lido pelo sensor ultrassônico de nome informado pelo *texto* no primeiro parâmetro é maior que 0.
```sh
UltraVeAlgo( var1 )
```

