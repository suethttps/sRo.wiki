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

 # Resgate (Sala de resgate


