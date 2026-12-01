SAC 2026/27, Tarefa 2, pontos 2.3 e 2.4

---

## 0. Notação

| Símbolo | Significado | Unidade |
|---|---|---|
| $\theta$ | ângulo da barra, medido a partir do repouso | rad |
| $\omega$ | velocidade angular do motor/hélice | rad/s |
| $u$ | sinal de comando (PWM) | µs |
| $J$ | momento de inércia da barra + motor em relação ao pivô | kg·m² |
| $x$ | distância pivô → motor (braço do impulso) | m |
| $k_T$ | constante de impulso, $T = k_T\,\omega^2$ | N/(rad/s)² |
| $b$ | coeficiente de atrito viscoso no pivô | N·m·s/rad |
| $Mgd$ | binário gravítico máximo (barra + motor) | N·m |
| $\varphi_0$ | $90^\circ - \theta_r$, com $\theta_r$ = ângulo de repouso abaixo da horizontal | rad |
| $\tau_m$ | constante de tempo do motor/ESC | s |
| $K_{pwm}$ | ganho PWM → velocidade | (rad/s)/µs |
| $PWM_{zm}$ | PWM da zona morta (abaixo dele o motor não roda) | µs |

---

## 1. Equação da barra (2.ª lei de Newton para a rotação)

Somar os binários em torno do pivô:

| Binário | Expressão | Sentido |
|---|---|---|
| Impulso | $x\,k_T\,\omega^2$ | sobe (+) |
| Atrito viscoso | $b\,\dot\theta$ | opõe-se ao movimento (−) |
| Gravidade | $Mgd\,\sin(\theta + \varphi_0)$ | desce (−) |

$$J\,\ddot\theta = x\,k_T\,\omega^2 - b\,\dot\theta - Mgd\,\sin(\theta + \varphi_0)$$

Dividir por $J$ e agrupar as constantes:

$$c = \frac{x\,k_T}{J}, \qquad \beta = \frac{b}{J}, \qquad \gamma = \frac{Mgd}{J}$$

$$\boxed{\ddot\theta = c\,\omega^2 - \beta\,\dot\theta - \gamma\,\sin(\theta + \varphi_0)}$$

> O braço da gravidade é $d\cos(\theta_r - \theta) = d\sin(\theta + 90^\circ - \theta_r) = d\sin(\theta + \varphi_0)$.

---

## 2. Equação do motor (1.ª ordem)

$$\boxed{\tau_m\,\dot\omega = -\omega + K_{pwm}\,(u - PWM_{zm})}$$

- $K_{pwm}(u - PWM_{zm})$ é a velocidade-alvo em regime permanente.
- $\tau_m$ é o tempo para atingir 63 % da variação.

---

## 3. Espaço de estados (não linear)

**3.1** Escolher os estados, a entrada e a saída:

$$x_1 = \omega, \qquad x_2 = \theta, \qquad x_3 = \dot\theta, \qquad u = PWM, \qquad y = \theta = x_2$$

**3.2** Escrever uma equação de 1.ª ordem por estado:

$$
\begin{cases}
\dot x_1 = f_1 = \dfrac{-x_1 + K_{pwm}\,(u - PWM_{zm})}{\tau_m} \\[2mm]
\dot x_2 = f_2 = x_3 \\[2mm]
\dot x_3 = f_3 = c\,x_1^2 - \beta\,x_3 - \gamma\,\sin(x_2 + \varphi_0)
\end{cases}
$$

**3.3** Identificar os termos não lineares (critério: se o estado duplicar, o termo duplica?):

- $c\,x_1^2$: não linear.
- $\gamma\,\sin(x_2 + \varphi_0)$: não linear.
- Todos os outros termos são lineares, ou constantes.

---

## 4. Ponto de equilíbrio

**4.1** Escolher o PWM de funcionamento $u_0$.

**4.2** Anular todas as derivadas, $\dot x_1 = \dot x_2 = \dot x_3 = 0$:

| Equação | Resultado | Significado |
|---|---|---|
| $\dot x_2 = 0$ | $x_{30} = 0$ | barra parada |
| $\dot x_1 = 0$ | $x_{10} = \omega_0 = K_{pwm}\,(u_0 - PWM_{zm})$ | motor na velocidade-alvo |
| $\dot x_3 = 0$ | $c\,\omega_0^2 = \gamma\,\sin(\theta_0 + \varphi_0)$ | impulso = gravidade |

**4.3** Resolver para o ângulo de equilíbrio:

$$\boxed{\theta_0 = x_{20} = \arcsin\!\left(\frac{c\,\omega_0^2}{\gamma}\right) - \varphi_0}$$

**4.4** Verificar a existência do equilíbrio:

- Se $c\,\omega_0^2/\gamma \le 1$, existe equilíbrio.
- Se $c\,\omega_0^2/\gamma > 1$, não existe equilíbrio: o impulso excede o binário gravítico máximo e a barra sobe até ao batente.
- O arcsin tem duas soluções, uma abaixo e outra acima da horizontal. Usar a de baixo, a estável (ver 7).

---

## 5. Linearização (Jacobiano)

**5.1** Definir os desvios em relação ao equilíbrio:

$$\delta x = x - x_0, \qquad \delta u = u - u_0, \qquad \delta y = y - y_0$$

**5.2** Calcular a matriz $A$: o elemento $(i, j)$ é $\partial f_i / \partial x_j$, avaliado no equilíbrio.

| | $\partial/\partial x_1$ | $\partial/\partial x_2$ | $\partial/\partial x_3$ |
|---|---|---|---|
| $f_1$ | $-1/\tau_m$ | $0$ | $0$ |
| $f_2$ | $0$ | $0$ | $1$ |
| $f_3$ | $2c\,\omega_0$ | $-\gamma\cos(\theta_0 + \varphi_0)$ | $-\beta$ |

Derivadas usadas: $\dfrac{d}{dx}(x^2) = 2x$ e $\dfrac{d}{dx}\sin(x + k) = \cos(x + k)$.

**5.3** Calcular a matriz $B$: o elemento $i$ é $\partial f_i / \partial u$. Calcular também $C$ (que estado é a saída) e $D$.

**5.4** Escrever o resultado. Para simplificar a escrita, define-se $k_g = \gamma\cos(\theta_0 + \varphi_0)$:

$$
A = \begin{bmatrix} -1/\tau_m & 0 & 0 \\ 0 & 0 & 1 \\ 2c\,\omega_0 & -k_g & -\beta \end{bmatrix},
\quad
B = \begin{bmatrix} K_{pwm}/\tau_m \\ 0 \\ 0 \end{bmatrix},
\quad
C = \begin{bmatrix} 0 & 1 & 0 \end{bmatrix},
\quad
D = 0
$$

$$\delta\dot x = A\,\delta x + B\,\delta u, \qquad \delta y = C\,\delta x + D\,\delta u$$

> A ordem dos estados é uma escolha. Com $x = [\theta,\ \dot\theta,\ \omega]$, como no `tarefa2_linearizacao.m`, as linhas e as colunas aparecem trocadas, mas o sistema é o mesmo.

---

## 6. Função de transferência (Laplace)

**6.1** Aplicar Laplace com condições iniciais nulas (os desvios são zero no equilíbrio): $\dot{(\cdot)} \to s$ e $\ddot{(\cdot)} \to s^2$.

**6.2** Motor:

$$s\,\Omega = -\frac{\Omega}{\tau_m} + \frac{K_{pwm}}{\tau_m}\,U
\;\;\Rightarrow\;\;
\frac{\Omega(s)}{U(s)} = \frac{K_{pwm}}{\tau_m\,s + 1}$$

**6.3** Barra:

$$s^2\,\Theta = 2c\,\omega_0\,\Omega - k_g\,\Theta - \beta\,s\,\Theta
\;\;\Rightarrow\;\;
\frac{\Theta(s)}{\Omega(s)} = \frac{2c\,\omega_0}{s^2 + \beta\,s + k_g}$$

**6.4** Multiplicar as duas (ligação em série):

$$\boxed{G(s) = \frac{\Theta(s)}{U(s)} = \frac{2c\,\omega_0\,K_{pwm}}{(\tau_m\,s + 1)\,(s^2 + \beta\,s + k_g)}}$$

Fórmula geral equivalente: $G(s) = C\,(sI - A)^{-1}B + D$.

No MATLAB:

```matlab
sys = ss(A, B, C, D);
G   = tf(sys);
damp(sys)           % polos, amortecimento e frequência natural
G_graus = G*180/pi; % saída em graus em vez de rad
```

---

## 7. Polos e estabilidade

**7.1** Polo do motor: $s = -1/\tau_m$, sempre estável.

**7.2** Polos da barra, a partir de $s^2 + \beta\,s + k_g = 0$:

$$s = \frac{-\beta \pm \sqrt{\beta^2 - 4k_g}}{2}, \qquad k_g = \gamma\cos(\theta_0 + \varphi_0)$$

**7.3** Classificar:

| Posição da barra | $\theta_0 + \varphi_0$ | $k_g$ | Polos | Sistema |
|---|---|---|---|---|
| Abaixo da horizontal, $\beta^2 > 4k_g$ | $< 90^\circ$ | $> 0$ | 2 reais negativos | estável, sem oscilação |
| Abaixo da horizontal, $\beta^2 < 4k_g$ | $< 90^\circ$ | $> 0$ | complexos, $\text{Re} = -\beta/2$ | estável, oscilatório |
| Na horizontal | $= 90^\circ$ | $0$ | $0$ e $-\beta$ | marginalmente estável |
| Acima da horizontal | $> 90^\circ$ | $< 0$ | um real **positivo** | **instável** |

**7.4** Interpretação: $-k_g$ é a "rigidez" da gravidade.

- Abaixo da horizontal: um desvio para cima aumenta o binário gravítico, que repõe a barra.
- Acima da horizontal: um desvio para cima diminui o binário gravítico, e a barra afasta-se.

Por isso, em malha aberta a barra só tem equilíbrios estáveis abaixo da horizontal. Para operar acima dela é necessário controlo em malha fechada (Tarefa 3).

---

## 8. Verificação com os valores atuais (provisórios)

Valores: $\gamma = 20{,}55$, $\beta = 5{,}36$, $c = 8{,}61\times10^{-7}$, $\tau_m = 0{,}08$, $K_{pwm} = 2{,}5$, $\theta_0 = 2{,}09^\circ$, $\varphi_0 = 0$.

$$\omega_0 = 932{,}8\ \text{rad/s}, \qquad k_g = 20{,}53$$

$$G(s) = \frac{0{,}05021}{s^3 + 17{,}86\,s^2 + 87{,}49\,s + 256{,}6}
= \frac{0{,}05021}{(s + 12{,}5)\,(s^2 + 5{,}36\,s + 20{,}53)} \quad [\text{rad/µs}]$$

Polos: $-12{,}5$ (motor) e $-2{,}68 \pm 3{,}65j$ (barra). Coincide com a saída do `damp` no MATLAB.

---

## 9. O que falta para a versão final

- [ ] Medir $\theta_r$ e calcular $\varphi_0 = 90^\circ - \theta_r$.
- [ ] Identificar de novo $c$ (ou $k_T$) e $\beta$ com o $\varphi_0$ real e os ensaios novos.
- [ ] Corrigir $J$ (usar `d_pivo_motor`) e pesar a barra (`m_braco`).
- [ ] Usar $K_{pwm}$ local no ponto de funcionamento (≈ 1,36 rad/s/µs perto de 1350 µs), não o valor de exemplo.
- [ ] Escolher $\theta_0$ com a barra no ar (ex.: ≈ 10°) e simular degraus pequenos (±10 a 20 µs).
- [ ] Apresentar os polos para um ângulo abaixo e outro acima da horizontal.
