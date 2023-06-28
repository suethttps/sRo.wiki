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
´´´sh
Pausa( var1 )
´´´
