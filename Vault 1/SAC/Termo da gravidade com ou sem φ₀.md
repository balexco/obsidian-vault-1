
SAC 2026/27, Tarefa 2

## Contexto

- O potenciómetro A0 é zerado na posição de repouso (`initTHETA`), por isso θ = 0 é a barra pousada na base.
- Em repouso, a barra está **apoiada na base, inclinada θr abaixo da horizontal**, e não pendurada na vertical.
- A dúvida: o termo da gravidade deve ter isto em conta?


## Abordagem A: sem φ₀ (φ₀ = 0)

**Equação:**

θ̈ = c·ω² − β·θ̇ − γ·sin(θ)

**Hipótese:** em θ = 0 a gravidade não faz binário, como num pêndulo pendurado na vertical.

**Equilíbrio:** c·ω₀² = γ·sin(θ₀)

**Linearização:** k_g = γ·cos(θ₀) > 0 para qualquer θ₀ < 90°, por isso o modelo é **sempre estável**.

**Vantagens:**

- Mais simples: não é preciso medir mais nada.
- É a forma que aparece no guião ("o termo gravítico contém sin α").

**Problemas:**

- Prevê que a barra sobe com qualquer PWM acima da zona morta. Na realidade fica pousada até ~1340 µs.
- Não reproduz o disparo até ao batente a 1400 µs.
- O c identificado a partir do equilíbrio sai ~10 a 15 vezes mais pequeno: atribui ao impulso só sin(2°) ≈ 3 % do binário gravítico, quando na realidade equilibra ~90 %.
- Não mostra a instabilidade acima da horizontal.

## Abordagem B: com φ₀

**Equação:**

θ̈ = c·ω² − β·θ̇ − γ·sin(θ + φ₀), com **φ₀ = 90° − θr**

**Hipótese:** o braço da gravidade é d·cos(ângulo em relação à horizontal) = d·sin(θ + φ₀).

**Equilíbrio:** c·ω₀² = γ·sin(θ₀ + φ₀), que só existe se c·ω₀²/γ ≤ 1.

**Linearização:** k_g = γ·cos(θ₀ + φ₀)

- abaixo da horizontal, k_g > 0: **estável**;
- acima da horizontal, k_g < 0: **polo positivo, instável**.

**Vantagens:**

- Explica o limiar de descolagem (~1340 µs): é preciso vencer γ·sin(φ₀) logo em θ = 0.
- Explica o disparo a 1400 µs: o impulso excede o binário gravítico máximo e não há equilíbrio.
- Dá um c (ou k_T) fisicamente coerente.
- Prepara a Tarefa 3: o controlador tem de estabilizar a barra acima da horizontal, e a extensão de compensação da gravidade por feedforward precisa do termo gravítico correto.

**Custos:**

- É preciso medir θr: com a barra pousada, um inclinómetro (app do telemóvel) ou um transferidor.
- É preciso identificar de novo o c com o φ₀ certo.
- No Simulink e no MATLAB é só mais uma constante: sin(θ + φ₀) em vez de sin(θ).

## Comparação com os dados que já temos

|PWM (µs)|Medido|Previsto sem φ₀ (parâmetros atuais)|
|---|---|---|
|1100|0° (pousada)|1,3°|
|1300|0° (pousada)|~3°|
|1350|2,1° (23/11) e 3 a 4° (20/11)|3,4°|
|1400|**dispara até ~76° (batente)**|4,0°|
|1500|76° (batente)|5,1°|


## O que muda em cada parte do trabalho

| Parte                             | Sem φ₀                               | Com φ₀                                         |
| --------------------------------- | ------------------------------------ | ---------------------------------------------- |
| Equação diferencial (2.3)         | sin(θ)                               | sin(θ + φ₀)                                    |
| Identificação de c / k_T          | a partir de sin(θ_eq)                | a partir de sin(θ_eq + φ₀)                     |
| Ponto de equilíbrio (2.4)         | qualquer θ₀                          | só existe se c·ω₀²/γ ≤ 1                       |
| Polos da linearização (2.4)       | sempre estáveis                      | estáveis abaixo, instáveis acima da horizontal |
| Simulação e comparação (2.6, 2.7) | só se aproxima para pequenos desvios | reproduz a descolagem e o disparo              |
| Simulink                          | bloco sin(θ)                         | bloco Constant φ₀ somado antes do sin          |
| Tarefa 3                          | planta sempre estável                | planta instável acima da horizontal            |
| Medições extra                    | nenhuma                              | θr (1 minuto)                                  |


## Nota: um meio-termo possível

Num **modelo linear** em torno de um ponto de funcionamento, a gravidade entra só pelo número k_g = γ·cos(θ₀ + φ₀). Se o professor preferir não usar o φ₀, uma alternativa é:

- manter o modelo linear;
- **identificar o k_g diretamente** a partir de degraus pequenos com a barra no ar, em vez de o calcular pela geometria.

O modelo fica correto localmente sem ser preciso o φ₀ explícito. A desvantagem é que o modelo não linear continua sem explicar a descolagem e o disparo.


## Perguntas para o professor

1. O termo da gravidade deve considerar que a barra, em repouso, está apoiada e inclinada (φ₀ ≠ 0)? Ou basta o sin(α) do guião?
2. Se não for preciso: como devemos justificar, na comparação com a experiência (2.7), que a barra só descola perto dos 1340 µs e dispara a 1400 µs?
3. É aceitável identificar o k_g (ou o modelo linear) diretamente a partir de degraus pequenos, em vez de pela geometria?
4. O modelo não linear deve incluir os batentes (θ = 0 e ~76°)?
5. Na linearização, devemos escolher um ponto de funcionamento abaixo da horizontal e mostrar também um acima, para discutir a estabilidade?