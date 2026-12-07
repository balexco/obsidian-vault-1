Spectrum analysis using the FFT

Notação usada:

- $FS$: frequência de amostragem
- $N$: comprimento da janela e da DFT
- $f_0$: frequência da sinusoide
- Resolução da DFT: $\Delta f = FS/N$
- Duração da janela de observação: $T_{obs} = N/FS$

Parâmetros das duas plataformas:

|Plataforma|$FS$|$N$|$\Delta f = FS/N$|$T_{obs}$|
|---|---|---|---|---|
|Matlab (FunSP_sinus_spectra_RectHamm.m)|8000 Hz|64|125 Hz|8 ms|
|STM32F7 (stm32f7_fft256_dma.c)|8000 Hz|256|31,25 Hz|32 ms|
|Osciloscópio (Tektronix, MATH FFT)|10000 Hz|2048|4,883 Hz|204,8 ms|

## Question 1

Relações entre os três eixos:

- Tempo contínuo para tempo discreto: $\omega = \Omega/FS = 2\pi f/FS$, logo $\omega/\pi = 2f/FS$
- DTFT para DFT: a DFT amostra a DTFT em $\omega_k = 2\pi k/N$, logo $k = N\omega/(2\pi) = N f/FS$
- Inversamente: $f = k\,FS/N$

O ponto $\omega/\pi = 1$ ($\omega = \pi$) corresponde à frequência de Nyquist.

|$f$ (Hz)|$\omega/\pi$|$k$ (geral)|$k$ ($N=256$, STM32)|$k$ ($N=64$, Matlab)|
|---|---|---|---|---|
|0|0|0|0|0|
|$FS/2 = 4000$|1|$N/2$|128|32|
|$FS = 8000$|2|$N$ (equivale a $k=0$)|256|64|

Pontos de interrogação: $f = 4000$ Hz e $k = N/2$.

Os eixos $f$ e $\omega/\pi$ são contínuos; o eixo $k$ é discreto, com passo $\Delta f = FS/N$ Hz ou $2/N$ em $\omega/\pi$.

## Question 2

$$\Delta f = \frac{FS}{N} = \frac{8000}{256} = 31{,}25 \text{ Hz}$$

Cada bin da DFT está separado do seguinte por 31,25 Hz. O bin $k$ corresponde a $f_k = 31{,}25\,k$ Hz.

## Question 3

1. Escrever o cosseno como soma de exponenciais complexas, com $\theta = 2\pi/(N-1)$:

$$w_H[n] = \alpha\, w_R[n] - \frac{1-\alpha}{2}\left(e^{j\theta n} + e^{-j\theta n}\right) w_R[n]$$

2. Propriedade da modulação: $e^{j\theta n}x[n] \leftrightarrow X(e^{j(\omega-\theta)})$. Logo:

$$W_H(e^{j\omega}) = \alpha\, W_R(e^{j\omega}) - \frac{1-\alpha}{2}\left[W_R(e^{j(\omega-\theta)}) + W_R(e^{j(\omega+\theta)})\right]$$

3. Transformada da janela retangular (soma geométrica):

$$W_R(e^{j\omega}) = \sum_{n=0}^{N-1} e^{-j\omega n} = \frac{1-e^{-j\omega N}}{1-e^{-j\omega}} = e^{-j\omega\frac{N-1}{2}}\frac{\sin(\omega N/2)}{\sin(\omega/2)}$$

Com $\sin(x) = x\,\mathrm{sinc}(x)$:

$$\frac{\sin(\omega N/2)}{\sin(\omega/2)} = \frac{(\omega N/2)\,\mathrm{sinc}(\omega N/2)}{(\omega/2)\,\mathrm{sinc}(\omega/2)} = N\frac{\mathrm{sinc}(\omega N/2)}{\mathrm{sinc}(\omega/2)}$$

$$W_R(e^{j\omega}) = N e^{-j\omega\frac{N-1}{2}}\frac{\mathrm{sinc}(\omega N/2)}{\mathrm{sinc}(\omega/2)}$$

4. Termo de fase das parcelas deslocadas:

$$e^{-j(\omega\mp\theta)\frac{N-1}{2}} = e^{-j\omega\frac{N-1}{2}}\, e^{\pm j\frac{2\pi}{N-1}\frac{N-1}{2}} = e^{-j\omega\frac{N-1}{2}}\, e^{\pm j\pi} = -e^{-j\omega\frac{N-1}{2}}$$

O fator $-1$ anula o sinal negativo do passo 2.

5. Pondo $N e^{-j\omega\frac{N-1}{2}}$ em evidência obtém-se a Equação (3):

$$W_{Hamm}(e^{j\omega}) = N e^{-j\omega\frac{N-1}{2}}\left(\alpha\frac{\mathrm{sinc}(\omega\frac{N}{2})}{\mathrm{sinc}(\frac{\omega}{2})} + \frac{1-\alpha}{2}\left(\frac{\mathrm{sinc}((\omega-\theta)\frac{N}{2})}{\mathrm{sinc}((\omega-\theta)\frac{1}{2})} + \frac{\mathrm{sinc}((\omega+\theta)\frac{N}{2})}{\mathrm{sinc}((\omega+\theta)\frac{1}{2})}\right)\right)$$

Interpretação: o espetro da janela de Hamming é a soma de três funções do tipo sinc periódico (a central com peso $\alpha$, as laterais deslocadas de $\pm 2\pi/(N-1)$ com peso $(1-\alpha)/2$). Os lóbulos laterais das três parcelas cancelam-se parcialmente, o que reduz os lóbulos secundários, à custa de um lóbulo principal com o dobro da largura (aprox. $8\pi/N$ contra $4\pi/N$).


## Question 4

A sinusoide janelada tem como DTFT a resposta em frequência da janela deslocada para $\pm\omega_0$:

$$X(e^{j\omega}) = \frac{1}{2j}\left[W(e^{j(\omega-\omega_0)}) - W(e^{j(\omega+\omega_0)})\right]$$

A DFT apenas amostra esta DTFT em $\omega_k = 2\pi k/N$. O que se vê em $|X[k]|$ depende da posição de $f_0$ relativamente à grelha de bins, ou seja, da parte fracionária de $f_0 N/FS$:

| Situação | Condição                          | Onde caem os bins (janela retangular)                                                               | Leakage            |
| -------- | --------------------------------- | --------------------------------------------------------------------------------------------------- | ------------------ |
| Mínimo   | $f_0 = k_0\,FS/N$ ($k_0$ inteiro) | Um bin no pico do lóbulo principal, os restantes nos zeros de $W_R$ (múltiplos de $2\pi/N$)         | Nulo: uma só risca |
| Máximo   | $f_0 = (k_0+0{,}5)\,FS/N$         | Dois bins iguais nos flancos do lóbulo principal, os restantes perto dos picos dos lóbulos laterais | Máximo             |

- Quando $f_0 N/FS$ é inteiro, a janela contém um número inteiro de períodos da sinusoide.
- Ao variar $f_0$, a grelha de bins "desliza" sobre $W$. A cada aumento de $\Delta f = FS/N$ a situação repete-se, com o pico deslocado de um bin. O leakage é, portanto, periódico em $f_0$ com período $FS/N$.
- No Matlab ($N=64$): período de 125 Hz. Mínimos em 500, 625, 750, ..., 1500 Hz; máximos em 562,5, 687,5, ... Hz. Com passos de 2,5 Hz, cada ciclo tem 50 passos.
- No caso pior (retangular), o pico desce para $2/\pi \approx 0{,}64$ do valor máximo (perda de 3,9 dB) e os bins afastados decaem só com $1/|k-k_0|$.

Com a janela de Hamming o efeito é menos visível porque:

- os lóbulos laterais são muito baixos (cerca de $-43$ dB), por isso o far-end leakage é sempre pequeno, qualquer que seja $f_0$;
- o lóbulo principal ocupa cerca de 4 bins, por isso mesmo com $f_0$ num bin há 3 bins não nulos ($k_0$ e $k_0\pm1$);
- a variação do pico entre o caso melhor e o pior é menor (cerca de 1,8 dB contra 3,9 dB)


## Question 5

Diferença de comportamento:

| |x = sin(OMEGA0*n/FS)|x = 0.5*exp(1j*OMEGA0*n/FS)|
|---|---|---|
|Componentes espectrais|Duas: $+\omega_0$ e $-\omega_0$ (equivale a $2\pi-\omega_0$)|Uma: apenas $+\omega_0$|
|Riscas em $0 \le k \le N-1$|Duas, em $k_0$ e $N-k_0$ (espetro simétrico)|Uma, em $k_0$|
|Forma do leakage à volta do pico|Assimétrica|Simétrica|
|Variação com $f_0$|Periódica em $FS/N$, mas a forma muda ligeiramente com $f_0$|Exatamente periódica: o padrão apenas se desloca, sem mudar de forma|

Justificação:

- $\sin(\omega_0 n) = \frac{1}{2j}\left(e^{j\omega_0 n} - e^{-j\omega_0 n}\right)$. Um sinal real tem espetro com simetria conjugada, $X[N-k] = X^*[k]$, logo existe sempre a réplica em $-\omega_0$.
- Com a janela retangular os lóbulos laterais decaem lentamente ($1/k$). Os lóbulos da réplica em $-\omega_0$ chegam à zona de $+\omega_0$ e somam-se, de forma complexa (com fase), ao leakage da componente em $+\omega_0$. Esta interferência torna o padrão assimétrico e dependente da distância de $f_0$ a 0 Hz e a $FS/2$.
- Com a exponencial complexa só existe $W(e^{j(\omega-\omega_0)})$. Não há interferência; o leakage é simétrico e o seu padrão só depende da parte fracionária de $f_0 N/FS$.

Verificação numérica ($N=64$, $f_0 = 1062{,}5$ Hz, meio bin, bins 4 a 12):

|Sinal|Magnitudes dos bins 4 a 12|
|---|---|
|sin|2,94 3,52 4,63 7,30 20,84 19,94 6,39 3,70 2,56|
|0,5 exp|2,28 2,92 4,08 6,80 20,37 20,37 6,80 4,08 2,92|

Nota: a condição de leakage nulo ($f_0 = k_0 FS/N$) é a mesma nos dois casos, porque aí os zeros de ambas as réplicas coincidem com os bins.

## Question 6A

O osciloscópio Tektronix (séries TDS1000/TDS2000/TBS1000) calcula a FFT com os 2048 pontos centrais do registo temporal. O espetro resultante tem 1024 pontos entre 0 Hz e a frequência de Nyquist.

- $N = 2048$
- Com $FS = 10$ kHz: $\Delta f = 10000/2048 \approx 4{,}883$ Hz e $T_{obs} = 204{,}8$ ms

## Question 6B

Segundo o que encontramos na internet Osciloscope FFT length: 2048

Procedimento (usa o comportamento cíclico da Questão 4):

1. Janela retangular no osciloscópio, $FS = 10$ kHz
2. Variar a frequência do gerador em passos de 0,1 Hz à volta de 650 Hz.
3. Registar duas frequências consecutivas $f_1$ e $f_2$ em que o leakage é mínimo (risca mais estreita e mais alta, saias mais baixas)
4. A distância entre mínimos é a resolução: $f_2 - f_1 = FS/N$, logo $N = FS/(f_2-f_1)$
5. Arredondar para a potência de 2 mais próxima.

Valores esperados com $N = 2048$:

| $k$ | $f_k = k \cdot 4{,}883$ Hz |
| --- | -------------------------- |
| 133 | 649,41 Hz                  |
| 134 | 654,30 Hz                  |

$N = 10000/4{,}88 \approx 2048$.

Os valores absolutos dos mínimos podem estar ligeiramente desviados porque os relógios do gerador e do osciloscópio não são iguais; o que interessa é o espaçamento entre mínimos.

## Question 7

$$\Delta f = \frac{FS}{N} = \frac{8000}{256} = 31{,}25 \text{ Hz}$$

- $FS = 8000$ Hz (AUDIO_FREQUENCY_8K)
- $N$ = PING_PONG_BUFFER_SIZE = 256
- Igual à Questão 2. A janela de análise dura $256/8000 = 32$ ms.

## Question 8

- O sinal de entrada é real (cbuf[i].imag = 0.0). Para um sinal real a DFT tem simetria conjugada: $X[N-k] = X^*[k]$, logo $|X[N-k]| = |X[k]|$.
- A segunda metade ($k = 128$ a $255$) é uma cópia espelhada da primeira e não traz informação nova.
- Pela Questão 1, $k = 0$ a $128$ cobre $0$ a $FS/2 = 4000$ Hz. Os bins $k = 129$ a $255$ correspondem a $4000$ a $8000$ Hz, que, pela periodicidade de $2\pi$ da DTFT, são as frequências negativas $-4000$ a $0$ Hz.
- Os 128 primeiros valores mostram assim todo o intervalo de Nyquist, de 0 a 3968,75 Hz.

## Question 9

Para não haver leakage com janela retangular, $f_0$ tem de ser múltiplo inteiro de $FS/N$ (número inteiro de períodos dentro da janela).

|Plataforma|$f_0 N/FS$|Períodos em $T_{obs}$|Resultado|
|---|---|---|---|
|STM32F7|$1500 \cdot 256/8000 = 48$|48 (em 32 ms)|Inteiro: uma risca no bin 48, sem leakage|
|Osciloscópio|$1500 \cdot 2048/10000 = 307{,}2$|307,2 (em 204,8 ms)|Não inteiro: leakage|

- No STM32F7, 1500 Hz coincide com o bin 48. Esse bin fica no pico do lóbulo principal e todos os outros caem nos zeros de $W_R$.
- No osciloscópio, 1500 Hz fica entre os bins 307 e 308. Nenhum bin coincide com $f_0$ e a sinusoide espalha-se por todos os bins.
- Para o osciloscópio, $1500 \cdot N/10000 = 0{,}15N$ nunca é inteiro para $N$ potência de 2, por isso 1500 Hz tem sempre leakage nesta configuração.
- O osciloscópio mostra a magnitude em dB (10 dB/div), o que torna o leakage muito visível; o STM32F7 usa escala linear.



## Question 10

|Plataforma|$f_0 N/FS$|Posição relativa aos bins|
|---|---|---|
|STM32F7|$1515 \cdot 256/8000 = 48{,}48$|Quase a meio entre os bins 48 e 49|
|Osciloscópio|$1515 \cdot 2048/10000 = 310{,}27$|Entre os bins 310 e 311|

- Em nenhuma das plataformas a janela contém um número inteiro de períodos, logo nenhum bin coincide com $f_0$ e há leakage em ambas.
- No STM32F7 o caso é próximo do pior possível (fração 0,48, perto de 0,5): dois bins altos e de amplitude semelhante (48 e 49) e leakage visível nos bins vizinhos, como na Figura 5 (direita).

## Question 11

O próximo bin acima de 1515 Hz é $k = 49$:

$$f_0 = 49 \cdot \frac{FS}{N} = 49 \cdot 31{,}25 = 1531{,}25 \text{ Hz}$$

- Nesta frequência a janela de 32 ms contém exatamente 49 períodos.
- O bin 49 fica no pico do lóbulo principal de $W_R$ deslocado para $f_0$ e todos os outros bins caem nos zeros: uma só risca, sem leakage.
- A frequência sem leakage seguinte seria $50 \cdot 31{,}25 = 1562{,}5$ Hz (período $FS/N$, Questão 4).

## Question 12

STM32F7 ($FS = 8$ kHz, Nyquist 4 kHz):

- O codec WM8994 tem um filtro anti-aliasing digital (filtro de decimação do conversor sigma-delta) com banda de passagem até cerca de $0{,}45\,FS \approx 3{,}6$ kHz e forte atenuação acima de $FS/2$.
- Uma sinusoide acima de 4 kHz é eliminada antes de chegar à FFT, por isso a risca desaparece. Na banda de transição pode aparecer ainda uma réplica fraca em $8000 - f_0$.

Osciloscópio ($FS = 10$ kHz, Nyquist 5 kHz):

- O osciloscópio tem largura de banda analógica de dezenas de MHz e não tem filtro anti-aliasing ajustado a 10 kS/s.
- Acima de 5 kHz há aliasing: a sinusoide aparece rebatida em $f_{alias} = FS - f_0 = 10000 - f_0$.
- Se $f_0$ aumenta, $f_{alias}$ diminui, e a risca desloca-se para a esquerda.

|$f_0$ (Hz)|$f_{alias}$ no osciloscópio (Hz)|
|---|---|
|5500|4500|
|6000|4000|
|8000|2000|
|10000|0|

## Question 13

STM32F7, sem leakage:

- $625/31{,}25 = 20$: a janela de 32 ms contém exatamente 20 períodos da onda.
- Uma onda periódica de 625 Hz só tem harmónicas em $m \cdot 625$ Hz, que caem nos bins $20m$ (20, 40, 60, 80, 100, 120 para $m = 1$ a $6$, abaixo de 4 kHz). Todas as componentes coincidem com bins, logo cada uma dá uma só risca.
- O filtro anti-aliasing do codec remove as harmónicas acima de 4 kHz, por isso não há componentes rebatidas.
- Na Figura 6 vêem-se as riscas isoladas, com amplitude decrescente com $m$.

Osciloscópio, com leakage:

- Em teoria, $625 \cdot 2048/10000 = 128$ também é inteiro, por isso a fundamental e as harmónicas abaixo de 5 kHz cairiam em bins.
- A diferença vem do aliasing: a onda dente de serra tem uma transição muito rápida e harmónicas com amplitude significativa até frequências muito acima de 5 kHz. Sem filtro anti-aliasing adequado, essas harmónicas rebatem para 0 a 5 kHz.
- A frequência do gerador não é exatamente 625 Hz em relação ao relógio do osciloscópio (o contador indica 625,004 Hz). Na harmónica $m$ o erro multiplica-se por $m$: para $m$ na ordem das centenas ou milhares, o desvio é uma fração apreciável de $\Delta f = 4{,}88$ Hz. Estas componentes rebatidas caem entre bins e produzem leakage.
- A escala em dB do osciloscópio torna visíveis componentes muito pequenas, que na escala linear do STM32F7 não se notam.

## Question 14

Sim, o comportamento é semelhante nas duas plataformas, porque as janelas de Hamming ($\alpha = 0{,}54$) e de Hanning ($\alpha = 0{,}50$) são da mesma família (Equação (2)).

|Propriedade|Retangular|Hamming|Hanning|
|---|---|---|---|
|Largura do lóbulo principal (zero a zero)|$4\pi/N$ (2 bins)|aprox. $8\pi/N$ (4 bins)|aprox. $8\pi/N$ (4 bins)|
|1.º lóbulo lateral|$-13$ dB|$-43$ dB|$-31$ dB|
|Decaimento dos lóbulos laterais|6 dB/oitava|6 dB/oitava|18 dB/oitava|
|Variação máxima do pico (scalloping)|3,9 dB|1,8 dB|1,4 dB|

O que se observa e é coerente com as simulações da Secção 3.2 (Figura 4):

- Near-end leakage limitado a poucos bins à volta do pico (lóbulo principal mais largo), em ambas as plataformas.
- Far-end leakage muito pequeno: no osciloscópio as saias da Figura 5 desaparecem e fica só a risca sobre o ruído de fundo (Figura 7); no STM32F7 aparece um pico estreito.
- Ao variar $f_0$, o padrão continua a ser periódico com período $FS/N$ (31,25 Hz no STM32F7, 4,88 Hz no osciloscópio), mas a variação é muito menor do que com a janela retangular: entre 3 bins significativos (quando $f_0$ coincide com um bin) e 4 bins (quando está a meio), sempre com far-end leakage baixo.
- Mesmo em $f_0 = k_0 FS/N$ deixa de haver uma só risca (como na retangular): passa a haver 3. É o compromisso esperado: pior resolução (near-end) em troca de muito menos far-end leakage, o que facilita distinguir sinusoides de amplitudes diferentes.
- Diferença fina entre as duas: a Hanning tem 1.º lóbulo lateral mais alto mas decai mais depressa, por isso no osciloscópio (escala em dB) os bins mais afastados ficam ainda mais baixos; a Hamming tem 1.º lóbulo mais baixo mas lóbulos afastados quase constantes. Na escala linear do STM32F7 esta diferença não se nota.