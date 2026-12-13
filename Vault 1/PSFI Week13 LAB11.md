# Lab 11: filtros adaptativos

## O que vamos fazer

Na placa há dois filtros FIR de 64 coeficientes que recebem o mesmo ruído:

1. Um filtro de referência (hREF), que faz de sistema "desconhecido".
2. Um filtro adaptativo (h), que começa a zeros e tem de aprender o hREF.

O erro é a diferença entre as saídas dos dois. O algoritmo NLMS ajusta h para que esse erro fique o mais pequeno possível.

No osciloscópio, o CH1 mostra a entrada (ruído) e o CH2 mostra o erro. No LCD, a azul está o hREF e a vermelho o h a aprender.

Depois vamos mudar a forma do hREF, o valor de beta, o sinal da atualização e o tipo de entrada.

## Teoria essencial

1. Identificação de sistemas: se os dois filtros dão a mesma saída para a mesma entrada, então h = hREF.
2. O erro quadrático médio é uma "taça" com um só mínimo, que fica em h = hREF.
3. Descida do gradiente: em cada passo, os coeficientes andam no sentido em que o erro desce.
4. NLMS: h = h + beta · erro · x / energia(x). Dividir pela energia faz com que a amplitude do sinal não importe.
5. Estabilidade: o NLMS converge se 0 < beta < 2 e é mais rápido com beta = 1.
6. Tempo de convergência: cerca de 64 / (beta(2 menos beta)) amostras, a 8000 amostras por segundo.
7. A entrada tem de ter todas as frequências (ruído branco). Só assim dá para aprender os 64 coeficientes.

## Respostas e previsões

### Q1

CH1 é a entrada e CH2 é o erro. No LCD, azul é o hREF e vermelho é o h.

O filtro aprende com os dados. Em cada amostra corrige os coeficientes para reduzir o erro. Quando h fica igual a hREF, as duas saídas ficam iguais e o erro vai para zero. É isto a identificação de sistemas.

Previsão com beta = 1e-3: o vermelho aproxima-se do azul aos poucos e fica praticamente igual ao fim de 20 a 30 s. O CH2 vai diminuindo até quase zero.

### Q2

Muda-se a forma do hREF, por exemplo trocando 0.15f por -0.15f para inverter o triângulo do meio.

O filtro continua a convergir, porque o algoritmo não depende da forma do alvo. A "taça" do erro continua a ter um só mínimo, agora no novo hREF.

Previsão: converge mais ou menos no mesmo tempo da Q1. Tirem fotos do LCD no início, a meio e no fim.

A única condição é que o sistema caiba em 64 coeficientes.

### Q3

Beta é o tamanho do passo. Quanto maior o beta, mais rápido converge. O resultado final é o mesmo em todos os casos: h = hREF e erro quase zero.

|beta|Previsão|
|---|---|
|1e-4|Muito lento, ao fim de 10 s quase nada mudou|
|1e-3|Converge em cerca de 20 a 30 s|
|1e-2|Converge em 2 a 3 s|
|1e-1|Quase instantâneo|

Aqui não há ruído e por isso um beta grande não tem desvantagem. Num sistema real com ruído, um beta grande deixa os coeficientes mais instáveis no fim.

### Q4

Com beta = 2 estamos no limite de estabilidade do NLMS. Cada passo é tão grande que ultrapassa o mínimo e cai à mesma distância do outro lado. O erro não diminui e os coeficientes ficam a oscilar à volta da forma certa, como na Fig. 10.

Acima de 2 o filtro diverge: os valores crescem sem parar.

### Q5

Trocar + por menos faz o algoritmo subir o gradiente em vez de descer. Afasta-se do mínimo e o erro aumenta. Como a "taça" não tem máximo, os coeficientes crescem sem limite e o sistema fica instável.

Previsão: o CH2 vai aumentando com o tempo. No LCD, o vermelho deve aparecer como uma cópia invertida do azul, cada vez maior, até sair do ecrã.

### Q6

Uma sinusoide só tem uma frequência. Dá para aprender só o ganho e a fase a 3 kHz, mas há 64 coeficientes para descobrir. Há muitas soluções possíveis que dão erro zero, por isso o filtro não encontra o hREF.

Previsão: o erro no CH2 fica quase zero muito depressa, em menos de 1 s, mas no LCD o vermelho não se parece com o azul. Aparece só uma pequena ondulação.

Mudar a amplitude não resolve, porque o NLMS normaliza. Mudar a frequência também não, porque continua a ser só uma frequência.

A solução é usar uma entrada com muitas frequências, como ruído branco, PRBS ou um chirp. Este conceito chama-se excitação persistente (pesquisa recomendada: Haykin, Adaptive Filter Theory).

Nota extra: na primeira amostra o seno vale 0, a energia é 0 e a conta dá 0/0. Se o vermelho desaparecer do LCD, a causa é esta. Corrige-se com energy + 1e-6f.