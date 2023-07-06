# Sensores

## Colorido

Tipo: Booleano

Descrição: Se cor lida pelo sensor de cor de nome informado é diferente de preto.


**Retorno**
Código

```
Colorido( var1 )
```

**Parâmetros**
**Quantidade: 1**

> **Prefix**: var1 <br>
**Nome**: Nome do Componente <br>
**Tipo**: Texto <br>
**Descrição**: Nome do Componente do Robô

Exemplos

```
Colorido("Nome do meu Sensor")
```
**Descrição**: Se cor lida pelo sensor de cor de nome "Nome do meu Sensor" é diferente de preto.

### Cor

Retorna um *texto* que representa o nome da cor lida pelo sensor de cor de nome informado pelo *texto* no primeiro parâmetro.
**Retorno**



**Tipo**: Texto

**Descrição**: Nome da cor lida pelo sensor de cor de nome informado.

Código

```
Cor( var1 )
```
Parâmetros

Quantidade: 1


> Prefix: var1
**Nome**: Nome do Componente
**Tipo**: Texto
**Descrição**: Nome do Componente do Robô

Exemplos

>
```
Cor("Nome do meu Sensor")
```
**Descrição**: Nome da cor lida pelo sensor de cor de nome "Nome do meu Sensor".

### CorAzul
Retorna um *número* que representa a tonalidade de azul lida pelo sensor de cor de nome informado pelo *texto* no primeiro parâmetro.## Sensor de Luz

### Luminosidade:

Retorna um número que que irá representar a intensidade de luz que o sensor de cor que será informado por *nomesensor* no primeiro parâmetro.

**Retorno**

**Tipo:** Número.

**Descrição:** Intensidade de luz lida pelo sensor de cor de nome informado.

**Código**
```
Luminosidade ( var1 )
```
**PARÂMETROS**

**Quantidade:** 1

> Prefix: var1 <br>
 Nome: Nome do Componente <br>
 Tipo: Texto <br>
 Descrição: Nome do Componente do Robô

EXEMPLOS
Luminosidade("Nome do meu Sensor")

Descrição: Intensidade de luz lida pelo sensor de cor de nome "Nome do meu Sensor".


Luz

Retorna um *número* que representa a intensidade de luz lida pelo sensor de cor de nome informado pelo *texto* no primeiro parâmetro.

RETORNO
Tipo: Número

Descrição: Intensidade de luz lida pelo sensor de cor de nome informado.

CÓDIGO
Luz( var1 )

PARÂMETROS
Quantidade: 1

> Prefix: var1 <br>
Nome: Nome do Componente <br>
Tipo: Texto <br>
Descrição: Nome do Componente do Robô <br>
EXEMPLOS
Luz("Nome do meu Sensor")

Descrição: Intensidade de luz lida pelo sensor de cor de nome "Nome do meu Sensor".

## Sensor Robô

### Bussola

Retorna um *número* que representa a direção (ângulo) em relação ao norte do controlador do robô.

**RETORNO**
**Tipo:** Número

**Descrição:** Direção (ângulo) em relação ao norte do controlador do robô.

**CÓDIGO**

> ```Bussola()```

**EXEMPLOS**
> Bussola() <br>
**Descrição:** Retorna a direção (ângulo) em relação ao norte do controlador do robô.

### Direção
Retorna um *número* que representa a direção (ângulo) em relação ao norte do controlador do robô.

**RETORNO**
**Tipo:** Número

**Descrição:** Direção (ângulo) em relação ao norte do controlador do robô.

**CÓDIGO**
```
Direcao()
```

**EXEMPLOS**
> Direcao()

**Descrição:** Retorna a direção (ângulo) em relação ao norte do controlador do robô.

### Inclinação
Retorna um *número* que representa a inclinação atual do controlador do robô.

**RETORNO**
**Tipo:** Número

**Descrição:** Inclinação atual do controlador do robô.

**CÓDIGO**
```
Inclinacao()
```

**EXEMPLOS**
> Inclinacao()

Descrição: Retorna a inclinação atual do controlador do robô.

### Velocidade

Retorna um *número* que representa a velocidade percebida pelo controlador do robô.

**RETORNO**
**Tipo:** Número

**Descrição:** Velocidade percebida pelo controlador do robô.

**CÓDIGO**
```
Velocidade()
```

**EXEMPLOS**
> Velocidade()

**Descrição:** Retorna a velocidade percebida pelo controlador do robô.

## Sensor Ultra

Retorna um *booleano* que representa se o valor lido pelo sensor ultrassônico de nome informado pelo *texto* no primeiro parâmetro é maior que 0.

**RETORNO**
**Tipo:** Booleano

**Descrição:** Se valor lido pelo sensor ultrassônico de nome informado é maior que 0.

**CÓDIGO**
```
TemAlgo( var1 )
```

**PARÂMETROS**
**Quantidade:** 1

> Prefix: var1 <br>
Nome: Nome do Componente<br>
Tipo: Texto<br>
Descrição: Nome do Componente do Robô<br>

**EXEMPLOS**
```
TemAlgo("Nome do meu Sensor")
```

**Descrição:** Se valor lido pelo sensor ultrassônico de nome "Nome do meu Sensor" é maior que 0.

### Ultra

Retorna um *número* que representa o distância lida pelo sensor ultrassônico de nome informado pelo *texto* no primeiro parâmetro.

**RETORNO**
**Tipo:** Número

**Descrição:** Distância lida pelo sensor ultrassônico de nome informado.

**CÓDIGO**
```
Ultra( var1 )
```

**PARÂMETROS**
**Quantidade:** 1

> Prefix: var1 <br>
Nome: Nome do Componente<br>
Tipo: Texto<br>
Descrição: Nome do Componente do Robô<br>

**EXEMPLOS**
```
Ultra("Nome do meu Sensor")
```

**Descrição:** Distância lida pelo sensor ultrassônico de nome "Nome do meu Sensor".

### Ultrassonico

Retorna um *número* que representa o distância lida pelo sensor ultrassônico de nome informado pelo *texto* no primeiro parâmetro.

**RETORNO**
**Tipo:** Número

**Descrição:** Distância lida pelo sensor ultrassônico de nome informado.

**CÓDIGO**
```
Ultrassonico( var1 )
```

**PARÂMETROS**
**Quantidade:** 1

> Prefix: var1 <br>
Nome: Nome do Componente<br>
Tipo: Texto<br>
Descrição: Nome do Componente do Robô<br>

**EXEMPLOS**
```
Ultrassonico("Nome do meu Sensor")
```

**Descrição:** Distância lida pelo sensor ultrassônico de nome "Nome do meu Sensor".

### UltraVeAlgo

Retorna um *booleano* que representa se o valor lido pelo sensor ultrassônico de nome informado pelo *texto* no primeiro parâmetro é maior que 0.

**RETORNO**
**Tipo:** Booleano

**Descrição:** Se valor lido pelo sensor ultrassônico de nome informado é maior que 0.

**CÓDIGO**
```
UltraVeAlgo( var1 )
```

**PARÂMETROS**
**Quantidade:** 1

> Prefix: var1 <br>
Nome: Nome do Componente<br>
Tipo: Texto<br>
Descrição: Nome do Componente do Robô<br>

**EXEMPLOS**
```
UltraVeAlgo("Nome do meu Sensor")
```

**Descrição:** Se valor lido pelo sensor ultrassônico de nome "Nome do meu Sensor" é maior que 0.

**Retorno**


**Tipo**: Número

**Descrição**: Tonalidade de azul lida pelo sensor de cor de nome informado.

Código
```
CorAzul( var1 )
```
Parâmetros

Quantidade: 1

> **Prefix**: var1 <br>
**Nome**: Nome do Componente <br>
**Tipo**: Texto <br>
**Descrição**: Nome do Componente do Robô <br>

Exemplos
```
CorAzul("Nome do meu Sensor")
```
Descrição: Tonalidade de azul lida pelo sensor de cor de nome "Nome do meu Sensor".


### CorVerde
Retorna um *número* que representa a tonalidade de verde lida pelo sensor de cor de nome informado pelo *texto* no primeiro parâmetro.
Retorno

**Tipo**: Número

**Descrição**: Tonalidade de verde lida pelo sensor de cor de nome informado.

Código
```
CorVerde( var1 )
```
Parâmetros

Quantidade: 1

>
Prefix: var1 <br>
**Nome**: Nome do Componente <br>
**Tipo**: Texto <br>
**Descrição**: Nome do Componente do Robô <br>

Exemplos

CorVerde("Nome do meu Sensor")
**Descrição**: Tonalidade de verde lida pelo sensor de cor de nome "Nome do meu Sensor".

### CorVermelho

Retorna um *número* que representa a tonalidade de vermelho lida pelo sensor de cor de nome informado pelo *texto* no primeiro parâmetro.
Retorno

**Tipo**: Número

**Descrição**: Tonalidade de vermelho lida pelo sensor de cor de nome informado.

Código

```CorVermelho( var1 )

```

Parâmetros

Quantidade: 1

>
**Prefix**: var1
**Nome**: Nome do Componente
**Tipo**: Texto
**Descrição**: Nome do Componente do Robô

Exemplos

```
CorVermelho("Nome do meu Sensor")
```
**Descrição**: Tonalidade de vermelho lida pelo sensor de cor de nome "Nome do meu Sensor".



## Toque
Retorna um *booleano* que representa o valor do sensor de toque de nome informado pelo *texto* no primeiro parâmetro

**
**Retorno**## Sensor de Luz

### Luminosidade:

Retorna um número que que irá representar a intensidade de luz que o sensor de cor que será informado por *nomesensor* no primeiro parâmetro.

**Retorno**

**Tipo:** Número.

**Descrição:** Intensidade de luz lida pelo sensor de cor de nome informado.

**Código**
```
Luminosidade ( var1 )
```
**PARÂMETROS**

**Quantidade:** 1

> Prefix: var1 <br>
 Nome: Nome do Componente <br>
 Tipo: Texto <br>
 Descrição: Nome do Componente do Robô

EXEMPLOS
Luminosidade("Nome do meu Sensor")

Descrição: Intensidade de luz lida pelo sensor de cor de nome "Nome do meu Sensor".


Luz

Retorna um *número* que representa a intensidade de luz lida pelo sensor de cor de nome informado pelo *texto* no primeiro parâmetro.

RETORNO
Tipo: Número

Descrição: Intensidade de luz lida pelo sensor de cor de nome informado.

CÓDIGO
Luz( var1 )

PARÂMETROS
Quantidade: 1

> Prefix: var1 <br>
Nome: Nome do Componente <br>
Tipo: Texto <br>
Descrição: Nome do Componente do Robô <br>
EXEMPLOS
Luz("Nome do meu Sensor")

Descrição: Intensidade de luz lida pelo sensor de cor de nome "Nome do meu Sensor".

## Sensor Robô

### Bussola

Retorna um *número* que representa a direção (ângulo) em relação ao norte do controlador do robô.

**RETORNO**
**Tipo:** Número

**Descrição:** Direção (ângulo) em relação ao norte do controlador do robô.

**CÓDIGO**

> ```Bussola()```

**EXEMPLOS**
> Bussola() <br>
**Descrição:** Retorna a direção (ângulo) em relação ao norte do controlador do robô.

### Direção
Retorna um *número* que representa a direção (ângulo) em relação ao norte do controlador do robô.

**RETORNO**
**Tipo:** Número

**Descrição:** Direção (ângulo) em relação ao norte do controlador do robô.

**CÓDIGO**
```
Direcao()
```

**EXEMPLOS**
> Direcao()

**Descrição:** Retorna a direção (ângulo) em relação ao norte do controlador do robô.

### Inclinação
Retorna um *número* que representa a inclinação atual do controlador do robô.

**RETORNO**
**Tipo:** Número

**Descrição:** Inclinação atual do controlador do robô.

**CÓDIGO**
```
Inclinacao()
```

**EXEMPLOS**
> Inclinacao()

Descrição: Retorna a inclinação atual do controlador do robô.

### Velocidade

Retorna um *número* que representa a velocidade percebida pelo controlador do robô.

**RETORNO**
**Tipo:** Número

**Descrição:** Velocidade percebida pelo controlador do robô.

**CÓDIGO**
```
Velocidade()
```

**EXEMPLOS**
> Velocidade()

**Descrição:** Retorna a velocidade percebida pelo controlador do robô.

## Sensor Ultra

Retorna um *booleano* que representa se o valor lido pelo sensor ultrassônico de nome informado pelo *texto* no primeiro parâmetro é maior que 0.

**RETORNO**
**Tipo:** Booleano

**Descrição:** Se valor lido pelo sensor ultrassônico de nome informado é maior que 0.

**CÓDIGO**
```
TemAlgo( var1 )
```

**PARÂMETROS**
**Quantidade:** 1

> Prefix: var1 <br>
Nome: Nome do Componente<br>
Tipo: Texto<br>
Descrição: Nome do Componente do Robô<br>

**EXEMPLOS**
```
TemAlgo("Nome do meu Sensor")
```

**Descrição:** Se valor lido pelo sensor ultrassônico de nome "Nome do meu Sensor" é maior que 0.

### Ultra

Retorna um *número* que representa o distância lida pelo sensor ultrassônico de nome informado pelo *texto* no primeiro parâmetro.

**RETORNO**
**Tipo:** Número

**Descrição:** Distância lida pelo sensor ultrassônico de nome informado.

**CÓDIGO**
```
Ultra( var1 )
```

**PARÂMETROS**
**Quantidade:** 1

> Prefix: var1 <br>
Nome: Nome do Componente<br>
Tipo: Texto<br>
Descrição: Nome do Componente do Robô<br>

**EXEMPLOS**
```
Ultra("Nome do meu Sensor")
```

**Descrição:** Distância lida pelo sensor ultrassônico de nome "Nome do meu Sensor".

### Ultrassonico

Retorna um *número* que representa o distância lida pelo sensor ultrassônico de nome informado pelo *texto* no primeiro parâmetro.

**RETORNO**
**Tipo:** Número

**Descrição:** Distância lida pelo sensor ultrassônico de nome informado.

**CÓDIGO**
```
Ultrassonico( var1 )
```

**PARÂMETROS**
**Quantidade:** 1

> Prefix: var1 <br>
Nome: Nome do Componente<br>
Tipo: Texto<br>
Descrição: Nome do Componente do Robô<br>

**EXEMPLOS**
```
Ultrassonico("Nome do meu Sensor")
```

**Descrição:** Distância lida pelo sensor ultrassônico de nome "Nome do meu Sensor".

### UltraVeAlgo

Retorna um *booleano* que representa se o valor lido pelo sensor ultrassônico de nome informado pelo *texto* no primeiro parâmetro é maior que 0.

**RETORNO**
**Tipo:** Booleano

**Descrição:** Se valor lido pelo sensor ultrassônico de nome informado é maior que 0.

**CÓDIGO**
```
UltraVeAlgo( var1 )
```

**PARÂMETROS**
**Quantidade:** 1

> Prefix: var1 <br>
Nome: Nome do Componente<br>
Tipo: Texto<br>
Descrição: Nome do Componente do Robô<br>

**EXEMPLOS**
```
UltraVeAlgo("Nome do meu Sensor")
```

**Descrição:** Se valor lido pelo sensor ultrassônico de nome "Nome do meu Sensor" é maior que 0.

**Tipo**: Booleano

**Descrição**: Valor do sensor de toque de nome informado.
Código

```
Toque( var1 )
```
Quantidade: 1

>
Prefix: var1
**Nome**: Nome do Componente
**Tipo**: Texto
**Descrição**: Nome do Componente do Robô

Exemplos

```
Toque("Nome do meu Sensor")
```
**Descrição**: Valor do sensor de toque de nome "Nome do meu Sensor".
Parâmetros

## Sensor de Luz

### Luminosidade:

Retorna um número que que irá representar a intensidade de luz que o sensor de cor que será informado por *nomesensor* no primeiro parâmetro.

**Retorno**

**Tipo:** Número.

**Descrição:** Intensidade de luz lida pelo sensor de cor de nome informado.

**Código**
```
Luminosidade ( var1 )
```
**PARÂMETROS**

**Quantidade:** 1

> Prefix: var1 <br>
 Nome: Nome do Componente <br>
 Tipo: Texto <br>
 Descrição: Nome do Componente do Robô

EXEMPLOS
Luminosidade("Nome do meu Sensor")

Descrição: Intensidade de luz lida pelo sensor de cor de nome "Nome do meu Sensor".


Luz

Retorna um *número* que representa a intensidade de luz lida pelo sensor de cor de nome informado pelo *texto* no primeiro parâmetro.

RETORNO
Tipo: Número

Descrição: Intensidade de luz lida pelo sensor de cor de nome informado.

CÓDIGO
Luz( var1 )

PARÂMETROS
Quantidade: 1

> Prefix: var1 <br>
Nome: Nome do Componente <br>
Tipo: Texto <br>
Descrição: Nome do Componente do Robô <br>
EXEMPLOS
Luz("Nome do meu Sensor")

Descrição: Intensidade de luz lida pelo sensor de cor de nome "Nome do meu Sensor".

## Sensor Robô

### Bussola

Retorna um *número* que representa a direção (ângulo) em relação ao norte do controlador do robô.

**RETORNO**
**Tipo:** Número

**Descrição:** Direção (ângulo) em relação ao norte do controlador do robô.

**CÓDIGO**

> ```Bussola()```

**EXEMPLOS**
> Bussola() <br>
**Descrição:** Retorna a direção (ângulo) em relação ao norte do controlador do robô.

### Direção
Retorna um *número* que representa a direção (ângulo) em relação ao norte do controlador do robô.

**RETORNO**
**Tipo:** Número

**Descrição:** Direção (ângulo) em relação ao norte do controlador do robô.

**CÓDIGO**
```
Direcao()
```

**EXEMPLOS**
> Direcao()

**Descrição:** Retorna a direção (ângulo) em relação ao norte do controlador do robô.

### Inclinação
Retorna um *número* que representa a inclinação atual do controlador do robô.

**RETORNO**
**Tipo:** Número

**Descrição:** Inclinação atual do controlador do robô.

**CÓDIGO**
```
Inclinacao()
```

**EXEMPLOS**
> Inclinacao()

Descrição: Retorna a inclinação atual do controlador do robô.

### Velocidade

Retorna um *número* que representa a velocidade percebida pelo controlador do robô.

**RETORNO**
**Tipo:** Número

**Descrição:** Velocidade percebida pelo controlador do robô.

**CÓDIGO**
```
Velocidade()
```

**EXEMPLOS**
> Velocidade()

**Descrição:** Retorna a velocidade percebida pelo controlador do robô.

## Sensor Ultra

Retorna um *booleano* que representa se o valor lido pelo sensor ultrassônico de nome informado pelo *texto* no primeiro parâmetro é maior que 0.

**RETORNO**
**Tipo:** Booleano

**Descrição:** Se valor lido pelo sensor ultrassônico de nome informado é maior que 0.

**CÓDIGO**
```
TemAlgo( var1 )
```

**PARÂMETROS**
**Quantidade:** 1

> Prefix: var1 <br>
Nome: Nome do Componente<br>
Tipo: Texto<br>
Descrição: Nome do Componente do Robô<br>

**EXEMPLOS**
```
TemAlgo("Nome do meu Sensor")
```

**Descrição:** Se valor lido pelo sensor ultrassônico de nome "Nome do meu Sensor" é maior que 0.

### Ultra

Retorna um *número* que representa o distância lida pelo sensor ultrassônico de nome informado pelo *texto* no primeiro parâmetro.

**RETORNO**
**Tipo:** Número

**Descrição:** Distância lida pelo sensor ultrassônico de nome informado.

**CÓDIGO**
```
Ultra( var1 )
```

**PARÂMETROS**
**Quantidade:** 1

> Prefix: var1 <br>
Nome: Nome do Componente<br>
Tipo: Texto<br>
Descrição: Nome do Componente do Robô<br>

**EXEMPLOS**
```
Ultra("Nome do meu Sensor")
```

**Descrição:** Distância lida pelo sensor ultrassônico de nome "Nome do meu Sensor".

### Ultrassonico

Retorna um *número* que representa o distância lida pelo sensor ultrassônico de nome informado pelo *texto* no primeiro parâmetro.

**RETORNO**
**Tipo:** Número

**Descrição:** Distância lida pelo sensor ultrassônico de nome informado.

**CÓDIGO**
```
Ultrassonico( var1 )
```

**PARÂMETROS**
**Quantidade:** 1

> Prefix: var1 <br>
Nome: Nome do Componente<br>
Tipo: Texto<br>
Descrição: Nome do Componente do Robô<br>

**EXEMPLOS**
```
Ultrassonico("Nome do meu Sensor")
```

**Descrição:** Distância lida pelo sensor ultrassônico de nome "Nome do meu Sensor".

### UltraVeAlgo

Retorna um *booleano* que representa se o valor lido pelo sensor ultrassônico de nome informado pelo *texto* no primeiro parâmetro é maior que 0.

**RETORNO**
**Tipo:** Booleano

**Descrição:** Se valor lido pelo sensor ultrassônico de nome informado é maior que 0.

**CÓDIGO**
```
UltraVeAlgo( var1 )
```

**PARÂMETROS**
**Quantidade:** 1

> Prefix: var1 <br>
Nome: Nome do Componente<br>
Tipo: Texto<br>
Descrição: Nome do Componente do Robô<br>

**EXEMPLOS**
```
UltraVeAlgo("Nome do meu Sensor")
```

**Descrição:** Se valor lido pelo sensor ultrassônico de nome "Nome do meu Sensor" é maior que 0.