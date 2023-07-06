# Objetivo:

Passar dos perigos e salvar as vitimas com um robô autônomo, que deverá reconhecer a arena sozinho por meio de seus sensores.

# Informações básicas:

Caso o robô fique preso em algum ponto da arena ele pode ser reiniciado no último checkpoint (marcados por pequenos marcadores cilíndricos de
cor laranja). O robô ganhará pontos quando alcançar novos checkpoints.
Algum lugar no trajeto terá uma sala quadrada ou retangular (a Sala de Resgate). A entrada para essa sala será demarcada por uma fita de cor
prateada no piso. Dentro da Sala de Resgate, o robô deve localizar e transportar vítimas vivas (pequenas bolas de cor prata) para a Área de Resgate verde e mortas (pequenas bolas escuras) para a Área de Resgate vermelha. Um Kit de Resgate (pequeno cubo azul) deve ser transportado para a Área de Resgate verde. O robô pode ganhar múltiplos multiplicadores por resgate de vítimas, ordem do resgate e entrega do Kit de Resgate.
O Piso da arena (ladrilhos do trajeto) possui um fundo claro e uma linha escura, representando a área do desastre e o caminho a ser seguido,
respectivamente.O espaço entre os ladrilhos deve ser mínimo (e não perfeito), sendo previsível pequenos desencaixes que podem servir de empecilho para o robô (completamente dentro da missão e descrição do desafio).
Cada perigo será pontuado apenas uma vez por cada direção no percurso.Pontos não serão dados para tentativas subsequentes dentro do percurso.

# Perigos do trajeto:

### Desviar de obstáculos - 15 pontos
Obstáculos são barreiras dentro de um determinado ladrilho que podem variar de cor e tamanho, forçando robô a desviar saindo da linha durante alguns instantes. Caso o robô desvie do obstáculo com sucesso será atribuído 15 pontos.
Os obstáculos não devem ocupar mais de um ladrilho e têm altura máxima de ½ ladrilho. Após desviar de um obstáculo, o robô deve retornar obrigatoriamente à linha subsequente na arena, não sendo permitido escolher outra linha.
O robô tem um tempo máximo de 50 segundos para retornar à linha após o desvio. Caso não consiga dentro desse limite, será considerado uma Falha de Progresso.
Durante a execução da Rotina, se o robô empurrar ou deslocar um obstáculo, seja ele pesado ou fixo ao ladrilho, o obstáculo permanecerá na nova posição, mesmo que isso atrapalhe o progresso do robô.

### Lombada (Redutor de Velocidade) - 5 pontos
Lombadas podem ser colocadas em qualquer lugar em um determinado ladrilho, pontuando 5 pontos cada quando superadas pelo robô.
Será considerada a pontuação de uma lombada caso o robô supere a mesma completamente, isso é, quando sua traseira sair das proximidades da mesma. 

### Gap (lacuna) - 10 pontos
Gaps (ou lacunas) são “falhas” na linha do percurso, que ao superadas pelo robô pontuam 10 pontos.
A pontuação só será dada caso o robô as complete com sucesso, atravessando de uma ponta a outra da gap.

### Rampa - 10 pontos
Ladrilhos em linha reta (podendo conter gaps e lombadas) com inclinação (para baixo ou para cima) de 15 a 25 graus, depois que o robô passar sua traseira por esta rampa será dado 10 pontos (fora aqueles dos perigos).

### Interseção com Marcações - 10 pontos
Interseções com Marcações são caminhos de 3 ou 4 ramificações presentes no percurso no qual o robô deve seguir o sentido indicado pelo marcador de cor verde (as dimensões da marcação verde estão definidas pela plataforma) diretamente anterior à interseção para alcançar 10 pontos.
A interseção será considerada superada (e sua pontuação dada) quando o robô seguir o caminho indicado pela marcação verde. Será considerada Falha de Progresso caso o robô não execute corretamente uma interseção, seguindo o caminho errado.

### Interseção sem Marcações - 10 pontos
Interseções sem Marcações são caminhos de 3 ou 4 ramificações presentes no percurso no qual o robô deve seguir reto para alcançar 10 pontos, mesmo que haja um marcador de cor verde diretamente após a interseção.
A interseção será considerada superada (e sua pontuação dada) quando o robô seguir reto. Será considerada Falha de Progresso caso o robô não execute corretamente uma interseção, seguindo o caminho errado.

### Beco Sem Saída - 10 pontos
Interseções com Marcações que possuem duas marcações de cor verde no trajeto do robô são consideradas “Becos sem Saída”, onde o robô deve seguir o sentido oposto pelos marcadores de cor verde diretamente anterior à interseção para alcançar 10 pontos
O Beco sem Saída será considerado superado (e sua pontuação dada) quando o robô seguir o caminho oposto indicado pelas duas marcações verdes. Será considerada Falha de Progresso caso o robô não execute o comando corretamente no perigo em questão, seguindo o caminho errado.


### Passagem - 0 pontos
Passagem é um perigo formado por três pedaços sólidos que podem ser colocados em linha reta. Superar esse perigo não atribui pontos, porém é necessário.

### Gangorras - 15 pontos
Ladrilhos de linha reta sem elementos pontuáveis inclinados em um pivô atuam como gangorras, que quando superadas pontuam 15 pontos. Gangorras possuem a mesma angulação de uma rampa e seu pivô é fixo ao chão.
A pontuação só será dada se o robô atravessar de uma ponta a outra do obstáculo. Caso aconteça uma falha de progresso, e a gangorra já tenha sido movimentada, ela voltará para sua posição original.

 # Resgate (Sala de resgate)
o resgate é o ponto máximo da tarefa do robô, eles devem entregar os kits de resgate e resgatar as vitimas na área segura triangular.
A sala de resgate tem o tamanho de 3x3 ou 3x4 ladrilhos .

### Componentes da sala de resgate
O resgate dispõe de várias tarefas que devem ser realizadas pelo robô para alcançar multiplicadores.
Pode ter dificuldades diferentes nos componentes dificuldade 1 e dificuldade 2.
A área de resgate é um triangulo retângulo, onde o Kit de Resgate e as Vítimas devem ser entregues para a atribuição de multiplicadores.
A área de resgate será colocada em uma das quinas da Sala de Resgate (que não estejam sendo bloqueadas pela entrada ou saída).
Após uma Falha de Progresso a Área de Resgate pode ser aleatorizada para um dos cantos (não obstruídos) da Sala de Resgate.

### Vitimas
As vitimas poderão estar em qualquer lugar da arena, divididas entre vitimas vivas (material prateado condutor) devem ser entregues na área de resgate verde, vitimas mortas (material escuro isolante) devem ser entregues na área de resgate vermelha.
Vítimas estarão localizadas aleatoriamente na Sala de Resgate.
Após uma Falha de Progresso o posicionamento das vítimas será aleatorizado para outros (ou os mesmos) locais.
Caso o robô lance a vítima para fora da área de resgate, ela só será reposicionada na próxima tentativa (Falha de Progresso).
Após o resgate de uma vítima não será mais possível modificar a posição da mesma.
A quantidade de vítimas é determinada pelo projetista da arena.

### Kit de resgate
Sera um pequeno cubo de cor azul que deve ser entregue à Área de Resgate para modificar os multiplicadores.
A colocação do Kit de resgate acontecerá de acordo com a escolha da própria equipe, sendo para Dificuldade 1 no ladrilho inicial, dentro do atuador do robô. Para Dificuldade 2 será em qualquer parte do caminho antes da Sala de Resgate, há meio ladrilho de distância de qualquer perigo.
A colocação do Kit de Resgate na linha do trajeto não necessariamente estará perfeitamente alinhada com a linha, podendo estar minimamente deslocada da mesma, e será decidida pelo elaborador do desenho da arena.

### Multiplicadores de resgate
São dados quando vítimas e o Kit de Resgate são entregues na Área de Resgate, isso é, estão completamente dentro da área segura (vermelha ou verde) e não estão mais em contato com o robô, onde são removidos para não atrapalhar a execução. 
Multiplicadores são acumulados e multiplicados pela pontuação total ao fim da execução do desafio.

**Resgate de Vítimas - Nível 1 e 2:**
Resgate de uma vítima viva entregue na área de resgate Verde - ×1.3
Resgate de uma vítima morta entregue na área de resgate Vermelha - ×1.3
Resgate de uma vítima viva ou morta entregue na área de resgate invertida - ×1.1

**Entrega de Kit de Resgate na área de Resgate Verde - Nível 1 e 2:**
Kit de Resgate Dificuldade 2 (kit na linha) - ×1.3
Kit de Resgate Dificuldade 1 (kit no robô) - ×1.6

**Entrega de Kit de Resgate na área de Resgate Vermelha - Nível 1 e 2:**
Kit de Resgate Dificuldade 2 (kit na linha) -× 1.1
Kit de Resgate Dificuldade 1 (kit no robô) - ×1.2

# Falhas de progresso
São eventos induzidos manualmente pelo botão de nova tentativa pela equipe.
Cada falha de progresso será contabilizada uma nova tentativa no ultimo checkpoint alcançado.

É considerada uma Falha de Progresso:
Quando a equipe declara uma Falha de Progresso manualmente.
Quando o robô perde a linha escura ou fica parado por 10 segundos.
Quando qualquer condição de Falha de Progresso descrita em algum Perigo do percurso é satisfeita.
Quando o robô atinge uma linha que não está na sequência planejada.

Observações:
Quando uma Falha de Progresso ocorre, o robô é posicionado no último checkpoint superado pelo robô virado para o sentido da Sala
de Resgate.
Não há limite de tentativas (ou Falhas de Progresso) a partir de um checkpoint.
A partir da terceira tentativa a equipe terá como opção continuar a execução para pontuar itens ainda não pontuados ou avançar para a primeira tentativa do próximo checkpoint no percurso.
O kit de resgate será mantido na mesma posição (até mesmo dentro do robô) quando ocorre uma Falha de Progresso.
Após uma Falha de Progresso, comportamentos relacionados às falhas descritos nos Perigos do trajeto serão realizados.

# Checkpoint
Um checkpoint é um ladrilho demarcado no qual o robô será manualmente colocado após uma Falha de Progresso.
Checkpoints não estarão posicionados em ladrilhos que possuem elementos pontuáveis.
O Ladrilho de Início em si é um checkpoint no qual o robô inicia-se.
Um marcador de checkpoint é um pequeno objeto cilíndrico de cor laranja usado para marcar quais ladrilhos são checkpoints.
O número de checkpoints e seus locais será predeterminado pelo elaborador do desenho da arena.
O checkpoint será considerado alcançado quando o robô entrar no ladrilho em questão.

# Pontuação de Checkpoints
Quando um robô alcança um Ladrilho Checkpoint ele ganhará pontos para cada ladrilho que passou desde o último checkpoint.
A pontuação por ladrilho dependerá de quantas tentativas o robô fez para alcançar o checkpoint.

# Rotina
A Rotina inicia-se quando a equipe decide executar sua programação.
O robô então é posicionado no Ladrilho de Início e deve começar a navegar o trajeto, superando os perigos, realizando o resgate de vítimas e a entrega do kit de resgate.
A trajetória das linhas oficiais de cada etapa da competição não será divulgada previamente em hipótese alguma. Assim, a capacidade do robô seguir um caminho desconhecido faz parte do desafio.

Observações:
O tempo de execução da Rotina é de 5 minutos.
Alguns elementos (como curvas, tamanho de obstáculos e outras pequenas alterações) podem ser alterados anteriormente ao início da Rotina, para evitar pré-mapeamento do desenho.
O robô não será alterado durante a Rotina, incluindo o posicionamento de seus componentes como o Atuador.

# Fim da rotina
A equipe pode optar para parar a Rotina a qualquer momento.
A pontuação e multiplicadores a serem consideradas sejam aquelas obtidas até o momento da desistência total. 
A Rotina também se encerra após 5 minutos (300 segundos), parando qualquer execução independente do local.

# Pontuação final
A pontuação final será dada como o inteiro mais próximo do resultado calculado a partir da fórmula abaixo:
Pontuação = (Pontuações do Trajeto) x (Multiplicadores de Resgate*)
Multiplicação de todos os multiplicadores obtidos.

# Condições de Ambiente
As condições da arena na competição podem ser diferentes das condições da arena no treino. Uma das condições que pode estar diferente é a iluminação. A iluminação muda de acordo com o horário da arena. Uma iluminação diferente pode influenciar no funcionamento dos sensores.
A calibragem dos sensores pode ser feita antes da participação da equipe. Porém, não será possível mexer na programação do robô após o começo da prova.
Outra condição de ambiente é a imperfeição de elementos da arena, que sofrem pequenas aleatorizações pelo simulador como parte da randomização de ambiente.