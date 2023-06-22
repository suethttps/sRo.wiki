Objetivo:
Passar dos perigos e salvar as vitimas com um robô autônomo, que deverá reconhecer a arena sozinho por meio de seus sensores.

Informações básicas:
Caso o robô fique preso em algum ponto da arena ele pode ser reiniciado no último checkpoint (marcados por pequenos marcadores cilíndricos de
cor laranja). O robô ganhará pontos quando alcançar novos checkpoints.
Algum lugar no trajeto terá uma sala quadrada ou retangular (a Sala de Resgate). A entrada para essa sala será demarcada por uma fita de cor
prateada no piso. Dentro da Sala de Resgate, o robô deve localizar e transportar vítimas vivas (pequenas bolas de cor prata) para a Área de Resgate verde e mortas (pequenas bolas escuras) para a Área de Resgate vermelha. Um Kit de Resgate (pequeno cubo azul) deve ser transportado para a Área de Resgate verde. O robô pode ganhar múltiplos multiplicadores por resgate de vítimas, ordem do resgate e entrega do Kit de Resgate.
O Piso da arena (ladrilhos do trajeto) possui um fundo claro e uma linha escura, representando a área do desastre e o caminho a ser seguido,
respectivamente.O espaço entre os ladrilhos deve ser mínimo (e não perfeito), sendo previsível pequenos desencaixes que podem servir de empecilho para o robô (completamente dentro da missão e descrição do desafio).
Cada perigo será pontuado apenas uma vez por cada direção no percurso.Pontos não serão dados para tentativas subsequentes dentro do percurso.

Perigos do trajeto:
Desviar de obstáculos - 15 pontos
Obstáculos são barreiras dentro de um determinado ladrilho que podem variar de cor e tamanho, forçando robô a desviar saindo da linha durante alguns instantes. Caso o robô desvie do obstáculo com sucesso será atribuído 15 pontos.
Os obstáculos não devem ocupar mais de um ladrilho e têm altura máxima de ½ ladrilho. Após desviar de um obstáculo, o robô deve retornar obrigatoriamente à linha subsequente na arena, não sendo permitido escolher outra linha.
O robô tem um tempo máximo de 50 segundos para retornar à linha após o desvio. Caso não consiga dentro desse limite, será considerado uma Falha de Progresso.
Durante a execução da Rotina, se o robô empurrar ou deslocar um obstáculo, seja ele pesado ou fixo ao ladrilho, o obstáculo permanecerá na nova posição, mesmo que isso atrapalhe o progresso do robô.

Lombada (Redutor de Velocidade) - 5 pontos
Lombadas podem ser colocadas em qualquer lugar em um determinado ladrilho, pontuando 5 pontos cada quando superadas pelo robô.
Será considerada a pontuação de uma lombada caso o robô supere a mesma completamente, isso é, quando sua traseira sair das proximidades da mesma. 

Gap (lacuna) - 10 pontos
Gaps (ou lacunas) são “falhas” na linha do percurso, que ao superadas pelo robô pontuam 10 pontos.
A pontuação só será dada caso o robô as complete com sucesso, atravessando de uma ponta a outra da gap.

Ladrilhos de linha reta na arena podem ser inclinados para criar rampas que elevam ou abaixam o piso. 
Se o robô conseguir subir ou descer a rampa, atribui-se 10 pontos, além de outros pontos possíveis por outros perigos presentes na rampa. 
No entanto, a pontuação só é considerada quando a traseira do robô completar o ladrilho. 
A rampa pode ter o tamanho de vários ladrilhos, mas é tratada como uma única rampa.

A angulação da rampa deve ficar entre 15 e 25 graus, onde a plataforma simulada por padrão utiliza valores próximos a 20°.


● A pontuação só será considerada caso a traseira do robô concluir o
ladrilho (subindo ou descendo).


Interseções com Marcações são pontos de encontro com caminhos de 3 ou 4 ramificações no percurso. O robô deve seguir o sentido indicado pelo marcador de cor verde que está imediatamente antes da interseção para ganhar 10 pontos.


● A interseção será considerada superada (e sua pontuação dada) quando o robô seguir o caminho indicado pela marcação verde.
Será considerada Falha de Progresso caso o robô não execute corretamente uma interseção, seguindo o caminho errado.


As dimensões da marcação verdes então definidas pelas plataformas.


Interseções sem Marcações são pontos de encontro com caminhos de 3 ou 4 ramificações no percurso. O robô deve seguir em linha reta, independentemente das opções disponíveis, para ganhar 10 pontos. 
Isso é válido mesmo se houver um marcador de cor verde imediatamente após a interseção.


● A interseção será considerada superada (e sua pontuação dada)
quando o robô seguir reto. Será considerada Falha de Progresso
caso o robô não execute corretamente uma interseção, seguindo o
caminho errado.


As Interseções com Marcações que possuem duas marcações de cor verde ao longo do trajeto do robô são chamadas de "Becos sem Saída". Nessas situações, o robô deve seguir o sentido oposto indicado pelos marcadores de cor verde imediatamente antes da interseção para ganhar 10 pontos.


● O Beco sem Saída será considerado superado (e sua pontuação
dada) quando o robô seguir o caminho oposto indicado pelas duas
marcações verdes. 
Será considerada Falha de Progresso caso o
robô não execute o comando corretamente no perigo em questão,
seguindo o caminho errado.


Para especificações da marcação verde, ver o perigo: Interseção
com Marcação.


Passagem é um perigo formado por 3 pedaços
sólidos que pode ser colocado em linhas retas, que
precisam ser superadas, porém não atribuem
pontuação.


Passagens são fixas ao piso e ocupam um espaço horizontal menor
que um ladrilho.

Passagens são fixas ao piso e ocupam um espaço horizontal menor
que um ladrilho.


● A pontuação só será dada caso o robô as complete com sucesso,
atravessando de uma ponta a outra da mesma.


Ladrilhos de linha reta sem elementos pontuáveis inclinados em um pivô atuam como gangorras, que quando superadas pontuam 15 pontos.


● A pontuação só será dada caso o robô as complete com sucesso,
atravessando de uma ponta a outra da mesma.
● Quando ocorre uma Falha de Progresso, e a gangorra já tiver sido
movimentada pelo robô, ela voltará para a sua posição inicial.


● O Resgate é a etapa final da tarefa atribuída ao robô, que consiste em entregar um kit de resgate e resgatar as vítimas em uma área segura triangular chamada Área de Resgate. A linha escura percorrida pelo robô termina na entrada da Sala de Resgate, que é demarcada por uma fita de cor prata.

● Assim como no trajeto demarcado com a linha, a resgate dispõe de várias
tarefas que devem ser realizadas pelo robô para alcançar multiplicadores,
esses que serão melhor explicados na seção de Multiplicadores de
Resgate deste caderno.

● Alguns componentes de resgate podem possuir diferentes dificuldades:
Dificuldade 1 e Dificuldade 2. Para mais informações sobre a escolha das
mesmas, ver Caderno Vermelho.

● A Área de Resgate é um triângulo retângulo onde o Kit de Resgate e as Vítimas devem ser entregues para receber multiplicadores, conforme explicado na seção de Multiplicadores de Resgate. Objetos que estejam completamente dentro da área de resgate e não estejam mais em contato com o robô serão considerados resgatados.

● Vítimas estarão localizadas aleatoriamente na Sala de Resgate;
● Após uma Falha de Progresso o posicionamento das vítimas será
aleatorizado para outros (ou os mesmos) locais;
● Caso o robô lance a vítima para fora da área de resgate, ela só será
reposicionada na próxima tentativa (Falha de Progresso);
● Após o resgate de uma vítima não será mais possível modificar a
posição da mesma;
● A quantidade de vítimas é determinada pelo projetista da arena;

● O Kit de Resgate é um pequeno cubo de cor azul
que deve ser entregue à Área de Resgate para
modificar os multiplicadores, explicados na seção
de Multiplicadores de Resgate. 

● A colocação do Kit de Resgate depende da escolha da equipe. Para a Dificuldade 1, o kit é colocado dentro do atuador do robô no ladrilho de início. Para a Dificuldade 2, o kit pode ser colocado em qualquer parte do percurso anterior à Sala de Resgate, a uma distância segura de qualquer perigo, após o último redutor de velocidade e o obstáculo antes da sala.

● A colocação do Kit de Resgate na linha do trajeto pode ter um pequeno deslocamento em relação à linha, determinado pelo elaborador do desenho da arena.

● Em caso de Falha de Progresso, o atuador do robô voltará ao seu estado padrão, o mesmo em que o robô foi construído.

Multiplicadores de Resgate

● Multiplicadores são dados quando vítimas e o Kit de Resgate são
entregues na Área de Resgate, isso é, estão completamente dentro da
área segura (vermelha ou verde) e não estão mais em contato com o robô,
onde são removidos para não atrapalhar a execução. Esses
multiplicadores são acumulados e multiplicados pela pontuação total ao
fim da execução do desafio (ver seção Fim da Rotina).

Falhas de Progresso (Tentativas)

● Falhas de Progresso podem ocorrer manualmente pela equipe pressionando o botão de nova tentativa ou devido a comportamentos inesperados do robô no percurso, como desvios do caminho correto. Cada falha de progresso resultará em uma nova tentativa a partir do último check point alcançado.

●Uma Falha de Progresso é considerada quando a equipe a declara, quando o robô perde a linha escura por 10 segundos, quando ocorre uma condição de Falha de Progresso descrita em algum perigo do percurso ou quando o robô atinge uma linha fora da sequência planejada.

● Após uma Falha de Progresso, o robô é posicionado no último check point superado, virado em direção à Sala de Resgate. Não há limite de tentativas a partir de um check point e, a partir da terceira tentativa, a equipe pode optar por continuar pontuando itens não pontuados ou avançar para a primeira tentativa do próximo check point.

●O kit de resgate permanece na mesma posição, inclusive dentro do robô, após uma Falha de Progresso. Comportamentos relacionados às falhas descritos nos perigos do trajeto serão realizados.

●Após uma Falha de Progresso, a programação do robô é reiniciada e executada novamente de forma automática.

● Um checkpoint é um ladrilho demarcado onde o robô é manualmente colocado após uma Falha de Progresso. Os checkpoints não são posicionados em ladrilhos que possuem elementos pontuáveis. 
 
● O Ladrilho de Início em si é um checkpoint onde o robô começa sua jornada. Um marcador de checkpoint é um pequeno objeto cilíndrico de cor laranja usado para identificar os ladrilhos que são checkpoints. O número e localização dos checkpoints são determinados antecipadamente pelo elaborador do desenho da arena. Um checkpoint é considerado alcançado quando o robô entra no ladrilho designado como checkpoint.

● Quando um robô alcança um Ladrilho Checkpoint ele ganhará pontos para
cada ladrilho que passou desde o último checkpoint. A pontuação por
ladrilho dependerá de quantas tentativas o robô fez para alcançar o
checkpoint, visível abaixo junto com um desenho que simula uma
execução.

● A Rotina inicia-se quando a equipe decide executar sua programação. O
robô então é posicionado no Ladrilho de Início e deve começar a navegar
o trajeto, superando os perigos, realizando o resgate de vítimas e a
entrega do kit de resgate. (como já descrito em outras seções deste
caderno)

● Observações:
● O tempo de execução da Rotina é de 5 minutos;
● Alguns elementos (como curvas, tamanho de obstáculos e outras
pequenas alterações) podem ser alterados anteriormente ao início
da Rotina, para evitar pré-mapeamento do desenho;
● O robô não será alterado durante a Rotina, incluindo o
posicionamento de seus componentes como o Atuador.

● A equipe não tem permissão para mudar o programa ou alterar o robô
após o início da Rotina.

● A equipe pode optar para parar a Rotina a qualquer momento, fazendo
com que a pontuação e multiplicadores a serem consideradas sejam
aquelas obtidas até o momento da desistência total da Rotina, e seu
tempo de execução, para efeito de desempate, será o tempo máximo da
Rotina (5 minutos). 

● A Rotina também se encerra após 5 minutos (300 segundos), parando
qualquer execução independente do local e considerando tudo o que foi
obtido até o momento da parada. 

● A pontuação final será dada como o inteiro mais próximo do resultado
calculado a partir da fórmula abaixo:
Pontuação = (Pontuações do Trajeto) x (Multiplicadores de Resgate*)
* Multiplicação de todos os multiplicadores obtidos(Vítimas e kit de
resgate).

Condições de Ambiente

● As condições de ambiente na competição podem ser diferentes das
condições de treino, os times devem estar preparados para ajustar os
robôs para a ocasião. Uma dessas condições é a iluminação, cada arena
possui condições de iluminação diferentes baseadas no horário da arena,
que podem influenciar diretamente a leitura dos sensores do robô. 

● As calibrações podem ser realizadas antes do momento oficial de
participação da equipe. No entanto, não é possível alterar a programação
do robô após o início da participação.

● Outra condição de ambiente é a imperfeição de elementos da arena, que
sofrem pequenas aleatorizações pelo simulador como parte da
randomização de ambiente, melhor descrito no Caderno Azul na
subseção de mesmo nome.

















