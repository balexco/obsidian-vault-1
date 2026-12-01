## Pessoa 1 - Introdução (slides 1–5, 1 min)

### Slide 1 - Capa
- "Somos o Grupo 1 e vamos apresentar o DormIoT........."

### Slide 2 - Separador "Problema" (passar logo)

### Slide 3 - O problema e o exemplo
- A temperatura, a humidade, a luz e o ruído do quarto têm influência direta na qualidade do sono.
- Muitas vezes não são tidos em conta: ninguém sabe se o quarto aqueceu às 3 da manhã ou se houve barulho durante a noite.
- Há pessoas mais sensíveis a estes parâmetros, como os bebés e os idosos *(apontar para as fotos)*.
- Para saber se o quarto está bem, os pais ou cuidadores têm de lá entrar, e arriscam acordar quem dorme.

### Slides 4-5 - O que faz o DormIoT
- O DormIoT é um dispositivo com um ESP8266 que monitoriza continuamente estas quatro condições e regista os movimentos na cama, para avaliar a agitação durante o sono.
- Os dados são acompanhados à distância, no telemóvel ou no computador.
- No quarto, basta carregar num botão: um LED acende 3 segundos a verde, amarelo ou vermelho e apaga-se para não perturbar o sono.


## Pessoa 2 - Arquitetura e limiares (slides 6-8, 1:30)

### Slide 6 - Separador "Arquitetura" (passar logo)

### Slide 7 - Diagrama
1. **Quarto (caixa da esquerda):** a Wemos D1 mini, com o ESP8266, lê os quatro sensores: temperatura e humidade (KY-015), luz (KY-018), movimento na cama (HC-SR04, ultrassons) e ruído (KY-037). Controla o LED RGB e o botão de pressão, que substituiu o KY-004 por ser maior e mais fácil de carregar às escuras.
2. **Comunicação:** de 5 em 5 segundos, o ESP envia os dados por Wi-Fi em JSON, pelo protocolo MQTT, para o broker Mosquitto. Os eventos (ruídos, movimentos, alertas) são enviados no momento em que acontecem.
3. **Armazenamento:** o Telegraf subscreve os tópicos MQTT e grava tudo no InfluxDB, uma base de dados de séries temporais. Cada leitura fica com a hora.
4. **Visualização:** o Grafana e a nossa aplicação web leem o InfluxDB por HTTP com consultas InfluxQL e mostram os gráficos.
5. **Telegram (por alto):** em paralelo, o Node-RED também recebe as mensagens do Mosquitto e envia um relatório para o Telegram. *"Já vamos ver isto a funcionar."*
6. **Fecho:** todos os servidores correm em contentores Docker num só computador.

### Slide 8 - Condições ideais
- Para classificar o quarto, usámos limiares da literatura científica *(apontar para a tabela)*.
- O estado do quarto é o pior dos quatro parâmetros. O movimento não entra na cor: serve só para ver a agitação.
- Os sensores de luz e som são simples e não medem lux nem decibéis, por isso foram calibrados no quarto.

A luz usa o valor analógico de 0 a 1023 (abaixo de 400 é verde, de 400 a 700 é amarelo, acima de 700 é vermelho). O ruído conta os ruídos no último minuto (0 é verde, 1 ou 2 é amarelo, 3 ou mais é vermelho).

## Pessoa 3 - Funcionamento: botão, LED e Telegram (slides 9-10, 1:30)

### Slide 9 - Separador "Funcionamento" (passar logo)

### Slide 10 - Como funciona
1. Ao carregar no botão, o ESP lê a luz nesse instante e calcula o estado do quarto.
2. O LED acende 3 segundos com essa cor (verde, amarelo ou vermelho) e apaga-se para não perturbar o sono.
3. Ao mesmo tempo, o ESP publica uma mensagem no tópico `sono/button`.
4. O Node-RED, que está subscrito aos tópicos do DormIoT, apanha essa mensagem, junta o último evento registado e formata o relatório.
5. O bot do Telegram envia o relatório ao responsável: temperatura, humidade, luz, ruídos e o estado do quarto.

### Demonstração ao vivo
1. **Condições normais:** carregar no botão. O LED acende a verde e, 1 a 2 segundos depois, chega a mensagem ao Telegram.
2. **Provocar um alerta.**
3. **Mostrar a mensagem.**


## Pessoa 4 - Demonstração na app web e no Grafana (slides 11-12, 2:30)

### Slide 11 - Separador "Demonstração" (passar logo e mudar para o browser)

### 1. Estado atual
- No topo: o estado do quarto, com a cor e o valor de cada parâmetro.
- No canto: "Online - último dado há X s". Se o dispositivo deixar de enviar dados durante mais de 1 minuto, passa a "Offline".
- *"A página atualiza sozinha a cada 5 segundos, sem recarregar."*

### 2. A noite
- Mostrar a faixa colorida: a passagem entre verde, amarelo e vermelho ao longo do tempo.
- Apontar para o momento da lanterna: *"Aqui está o alerta que provocámos há pouco."*

### 3. Detalhe por parâmetro
- Clicar em **Temperatura**
- Clicar em **Ruído** 
- Clicar em **Movimento**
- As barras por minuto só atualizam no fim de cada minuto...

### 4. Resumo da noite
- A percentagem do tempo em verde, amarelo e vermelho, o número de alertas e a hora de maior agitação.
- A nota de 0 a 100: *"70 % vem do tempo em que o quarto esteve verde e 30 % dos minutos calmos, com 2 ou menos ruídos e movimentos."*

### 5. Grafana
- Mudar de separador: *"Os mesmos dados, lidos do InfluxDB, também estão no Grafana."*
- Mostrar rapidamente os painéis: valores atuais, evolução da temperatura, da humidade e da luz, ruídos e movimentos por minuto, alertas e eventos.
- *"Criámos a aplicação web para ter uma interface mais simples para o responsável, mas o Grafana continua disponível."*
