# DormIoT - Guia de instalação e utilização

Guia passo a passo para pôr o sistema DormIoT a funcionar num PC com Windows: desde a instalação do Docker até receber os dados reais do ESP8266.

---

## 1. Como o sistema funciona

```
ESP8266 ──Wi-Fi/MQTT──► Mosquitto (1883) ──► Telegraf ──► InfluxDB 1.8 (8086) ──► Grafana (3000)
                               │                                    └──────────► App web DormIoT (8080)
                               └──► Node-RED (1880) ──► Telegram
```

- O **ESP8266** lê os sensores e publica os dados por MQTT, em formato JSON.
- O **Mosquitto** é o broker MQTT: recebe as mensagens e entrega-as a quem as subscreve.
- O **Telegraf** subscreve os tópicos e grava os dados no **InfluxDB** (base de dados `sensores`).
- O **Grafana** e a **app web** leem o InfluxDB e mostram os gráficos.
- O **Node-RED** envia o relatório para o Telegram quando se carrega no botão.

Todos os servidores correm em contentores **Docker** num único PC: o "PC servidor". Os outros PCs só precisam de um browser.

### Tópicos MQTT publicados pelo ESP

|Tópico|Quando|Conteúdo principal|
|---|---|---|
|`sono/telemetry`|a cada 5 s|`temperatura`, `humidade`, `luz`, `distancia`, `ruidos_ultimo_min`, `estado`, `estado_num`, `estado_temp_num`, `estado_hum_num`, `estado_luz_num`, `estado_ruido_num`|
|`sono/minute`|a cada 60 s|`ruidos_min`, `movimentos_min`, `ruidos_total`, `movimentos_total`, `alertas_amarelo`, `alertas_vermelho`, `alertas_total`|
|`sono/events`|em cada evento|`tipo` (`ruido`, `movimento` ou `alerta`), `nivel` (só nos alertas), `distancia`, `valor`|
|`sono/last_event`|em cada evento|igual ao anterior, com _retain_ (o broker guarda o último)|
|`sono/button`|ao carregar no botão|`estado_led`, `temperatura`, `humidade`, `luz`, `ruidos_ultimo_min`|

Os estados em número: `0` = verde, `1` = amarelo, `2` = vermelho.

---

## 2. O que é cada ficheiro

```
Projeto DormIoT/
├── docker-compose.yml     todos os serviços Docker (Mosquitto, InfluxDB, Telegraf, Grafana, Node-RED, app web, simulador)
├── mosquitto.conf         configuração do broker MQTT (porta 1883, sem autenticação)
├── telegraf.conf          lê os tópicos sono/... e grava no InfluxDB (um measurement por tópico)
├── README.md              resumo rápido dos comandos
├── CLAUDE.md              instruções usadas pelo Claude no VS Code para criar a app
├── web/                   app web DormIoT (http://localhost:8080)
│   ├── Dockerfile         como construir o contentor da app
│   ├── app.py             servidor Flask: consulta o InfluxDB e envia os dados à página
│   ├── config.py          nomes dos campos, tópicos, limiares e tempos (é aqui que se ajusta)
│   └── static/
│       ├── index.html     página principal (painel)
│       ├── ideal.html     página "Condições ideais"
│       ├── app.js         lógica da página: pede os dados, desenha os gráficos, atualiza sozinho
│       ├── style.css      aspeto visual
│       └── vendor/chart.umd.min.js   biblioteca dos gráficos (Chart.js), local para funcionar sem internet
├── simulador/             finge ser o ESP: publica uma "noite" de dados de teste
└── DormIoT/               firmware do ESP8266 (projeto PlatformIO)
    ├── platformio.ini     placa (Wemos D1 mini), bibliotecas e velocidade do Serial
    ├── include/config.h   Wi-Fi, IP do broker MQTT e nomes dos tópicos
    └── src/main.cpp       código principal: sensores, limiares, LED, botão e envio MQTT
```

**Measurements no InfluxDB** (criados pelo `telegraf.conf`):

|Tópico|Measurement|
|---|---|
|`sono/telemetry`|`telemetria`|
|`sono/minute`|`por_minuto`|
|`sono/events`|`eventos`|
|`sono/last_event`|`ultimo_evento`|

---

## 3. Instalar o que é preciso (só uma vez)

### 3.1 Docker Desktop

1. Descarregar o Docker Desktop para Windows em [docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop/).
2. Correr o instalador e deixar marcada a opção **Use WSL 2**.
3. Reiniciar o PC quando for pedido.
4. Abrir o Docker Desktop, aceitar os termos e esperar até aparecer **Engine running** no canto inferior esquerdo.
5. Confirmar num terminal (PowerShell):
    
    ```
    docker --version
    docker compose version
    ```
    

Se o Docker der erro com o WSL, abrir o PowerShell **como administrador**, correr o comando abaixo e reiniciar o PC:

```
wsl --update
```

### 3.2 VS Code e PlatformIO

1. Instalar o [VS Code](https://code.visualstudio.com/).
2. Em Extensões (Ctrl+Shift+X), instalar **PlatformIO IDE**. Só é preciso no PC que vai programar o ESP.
3. Opcional: instalar a extensão **Claude Code**, para fazer alterações ao projeto.

### 3.3 MQTT Explorer (recomendado)

Instalar o [MQTT Explorer](https://mqtt-explorer.com/). Serve para ver as mensagens que chegam ao broker e para enviar mensagens de teste.

---

## 4. Pôr o sistema a funcionar

1. Copiar a pasta **Projeto DormIoT** inteira para o PC.
2. Abrir o **Docker Desktop** e esperar pelo "Engine running". O Docker tem de estar aberto sempre que se usa o sistema.
3. Abrir a pasta no VS Code (Ficheiro → Abrir pasta) e abrir um terminal (Terminal → New Terminal).
4. Arrancar todos os serviços:
    
    ```
    docker compose up -d --build
    ```
    
    Da primeira vez demora alguns minutos, porque descarrega as imagens e constrói a app.
5. Confirmar que está tudo a correr. Todos os serviços devem aparecer como `running`:
    
    ```
    docker compose ps
    ```
    
6. Abrir no browser:

|Serviço|Endereço|Notas|
|---|---|---|
|App web DormIoT|http://localhost:8080|painel principal|
|Grafana|http://localhost:3000|utilizador `admin`, password `admin`|
|Node-RED|http://localhost:1880|relatório para o Telegram|
|InfluxDB|http://localhost:8086|base de dados `sensores` (sem página web na versão 1.8)|

### 4.1 Ligar o Grafana ao InfluxDB (só uma vez)

1. No Grafana: **Connections → Data sources → Add data source → InfluxDB**.
2. Preencher:
    - **Query language:** `InfluxQL`
    - **URL:** `http://influxdb:8086`
    - **Database:** `sensores`
3. Carregar em **Save & test**. Deve aparecer uma mensagem a verde.

O URL é `influxdb` e não `localhost`, porque o Grafana corre dentro do Docker e chega ao InfluxDB pelo nome do serviço.

---

## 5. Testar com o simulador (sem o ESP)

O simulador publica no Mosquitto uma "noite" de dados (comprimida em 20 minutos, que se repete), com o mesmo JSON do firmware.

|Ação|Comando|
|---|---|
|Ligar o simulador|`docker compose --profile teste up -d`|
|Desligar o simulador|`docker compose stop simulador`|
|Ver o que está a enviar|`docker compose logs -f simulador` (Ctrl+C para sair)|

O simulador **não** arranca com o `docker compose up -d` normal: é preciso o `--profile teste`.

Para confirmar que os dados chegam ao InfluxDB:

```
docker compose exec influxdb influx -database sensores -execute "SHOW MEASUREMENTS"
docker compose exec influxdb influx -database sensores -execute "SELECT * FROM telemetria ORDER BY time DESC LIMIT 5"
```

---

## 6. Limpar a base de dados

Apaga **todos** os dados guardados: os de teste e os reais. Fazer sempre antes de começar uma noite real ou antes de uma demonstração.

1. Desligar primeiro o simulador. Se ficar ligado, volta a encher a base de dados:
    
    ```
    docker compose stop simulador
    ```
    
2. Apagar a base de dados e criá-la de novo, vazia:
    
    ```
    docker compose exec influxdb influx -execute "DROP DATABASE sensores"
    docker compose exec influxdb influx -execute "CREATE DATABASE sensores"
    ```
    
    O segundo comando é obrigatório. O Telegraf não cria a base de dados sozinho e, sem ela, deixa de gravar.
3. Atualizar a app web. Deve indicar "sem dados" e "Offline".

**Não** usar `docker compose down -v` para limpar. Esse comando apaga também as configurações do Grafana e os fluxos do Node-RED.

---

## 7. Receber os dados reais do ESP8266

### 7.1 Regras de rede

- O ESP8266 envia os dados para **um só PC**: o PC servidor, onde corre o Docker.
- O ESP e o PC servidor têm de estar **na mesma rede Wi-Fi** (por exemplo, o hotspot do telemóvel).
- O ESP8266 **só funciona em 2,4 GHz**. No hotspot do iPhone, ativar **Maximizar compatibilidade** (Definições → Hotspot pessoal).
- O IP do PC servidor pode mudar sempre que se liga à rede. Confirmar o IP **antes de cada teste**.

### 7.2 Preparar o PC servidor

1. Ligar o PC servidor à mesma rede Wi-Fi que o ESP vai usar.
2. Ver o IP do PC. Num terminal, correr o comando abaixo e procurar, no adaptador **Wi-Fi**, a linha **Endereço IPv4** (ex.: `172.20.10.3`):
    
    ```
    ipconfig
    ```
    
3. Desligar o simulador e limpar os dados de teste (secção 6).
4. Confirmar que o sistema está a correr:
    
    ```
    docker compose up -d
    ```
    
5. Abrir a porta 1883 na firewall do Windows, só da primeira vez. No PowerShell **como administrador**:
    
    ```
    New-NetFirewallRule -DisplayName "DormIoT MQTT 1883" -Direction Inbound -Protocol TCP -LocalPort 1883 -Action Allow
    ```
    
    Se o Windows perguntar se a rede é pública ou privada, escolher **Privada**.

### 7.3 Alterar o `config.h` do ESP

No VS Code, abrir a pasta **DormIoT** (o projeto PlatformIO) e editar `include/config.h`:

```cpp
// ---------- Wi-Fi (o ESP8266 só funciona em 2,4 GHz) ----------
#define WIFI_SSID     "NOME_DA_REDE"          // nome do hotspot / Wi-Fi
#define WIFI_PASS     "PASSWORD_DA_REDE"      // password do Wi-Fi

// ---------- Broker MQTT (Mosquitto no PC servidor) ----------
#define MQTT_SERVER   "172.20.10.3"           // IPv4 do PC servidor (passo 7.2)
#define MQTT_PORT     1883
```

- Só é preciso mudar o `WIFI_SSID` e o `WIFI_PASS` se a rede mudar.
- O `MQTT_SERVER` tem de ser **sempre** o IP atual do PC servidor.
- Os tópicos e o `DEVICE_ID` ficam como estão.

O `config.h` tem a password do Wi-Fi. Não o ponham num repositório público.

### 7.4 Enviar o código para o ESP

1. Ligar a Wemos D1 mini ao PC por USB.
2. Na barra azul do fundo do VS Code (PlatformIO), carregar na seta **→ (Upload)**.
3. Depois de "SUCCESS", abrir o **Serial Monitor** (ícone da ficha, na mesma barra). A velocidade é 115200.
4. Devem aparecer estas linhas:
    
    ```
    Wi-Fi ligado. IP da Wemos: 172.20.10.x
    A ligar ao broker MQTT 172.20.10.3:1883 ... ligado!
    ```
    
    E depois, a cada 5 s, uma linha com `T=... | H=... | Luz(A0)=... | MQTT=OK`.

### 7.5 Confirmar que os dados chegam

1. **MQTT Explorer:** ligar a `localhost`, porta `1883`, no PC servidor. Devem aparecer os tópicos `sono/telemetry`, `sono/minute`, etc.
2. **InfluxDB:**
    
    ```
    docker compose exec influxdb influx -database sensores -execute "SELECT * FROM telemetria ORDER BY time DESC LIMIT 5"
    ```
    
3. **App web:** abrir http://localhost:8080. O indicador no canto deve passar a **Online**.

### 7.6 Ver o site a partir de outro PC

- **Na mesma rede Wi-Fi:** abrir `http://IP-DO-PC-SERVIDOR:8080` (app) ou `:3000` (Grafana).
- **À distância (cada um em sua casa):** instalar o [Tailscale](https://tailscale.com/) nos dois PCs, entrar na mesma rede Tailscale e usar o IP Tailscale do PC servidor (`100.x.x.x`), ex.: `http://100.x.x.x:8080`.
- O ESP continua a usar o IP do PC servidor **na rede Wi-Fi local**, nunca o IP do Tailscale.

---

## 8. Calibração (luz e ruído)

O KY-018 não mede lux e o KY-037 não mede dB, por isso os limiares têm de ser ajustados com o sensor real.

1. Em `DormIoT/src/main.cpp`, pôr `#define MODO_CALIBRACAO 1` e fazer Upload.
2. No Serial Monitor aparecem `Luz A0`, `Som D0` e `Dist` 5 vezes por segundo.
3. Medir a luz com o quarto às escuras e com uma luz fraca de presença, e ajustar:
    
    ```cpp
    const int LUZ_A0_1LUX  = 400;  // abaixo disto: verde
    const int LUZ_A0_10LUX = 700;  // acima disto: vermelho
    ```
    
4. Ajustar o potenciómetro do KY-037 até o `Som D0` mudar com uma conversa baixa a ~1 m. Se o sinal estiver invertido, trocar `SOM_ATIVO` para `LOW`.
5. Voltar a pôr `MODO_CALIBRACAO 0` e fazer Upload.
6. Atualizar os mesmos limiares em `web/config.py` (`LIMIARES`), para as faixas dos gráficos coincidirem, e reiniciar a app:
    
    ```
    docker compose restart web
    ```
    

As cores do painel vêm dos campos `estado_*_num` calculados pelo ESP (iguais ao LED). O `config.py` só controla as faixas desenhadas nos gráficos.

---

## 9. Relatório no Telegram (Node-RED)

A mensagem de `sono/button` já traz o estado do LED e os valores atuais. O nó **function** do Node-RED pode usá-la diretamente:

```javascript
const CHAT_ID = 123456789; // Chat ID pessoal ou do grupo (negativo)

if (msg.topic === "sono/last_event") { flow.set("evt", msg.payload); return null; }
if (msg.topic !== "sono/button") return null;

const b = msg.payload;
const e = flow.get("evt") || {};

const texto =
    "DormIoT - estado do quarto: " + b.estado_led + "\n" +
    "Temperatura: " + b.temperatura + " °C\n" +
    "Humidade: " + b.humidade + " %\n" +
    "Luz (A0): " + b.luz + "\n" +
    "Ruídos no último minuto: " + b.ruidos_ultimo_min + "\n\n" +
    "Último evento: " + (e.tipo || "nenhum") + (e.nivel ? " (" + e.nivel + ")" : "");

msg.payload = { chatId: CHAT_ID, type: "message", content: texto };
return msg;
```

O nó **mqtt in** usa o servidor `mosquitto`, a porta `1883`, o tópico `sono/#` e o output "auto-detect". A seguir vem o nó **Telegram sender**, com o token do bot. Os passos completos estão no guia "DormIoT – Node-RED → Telegram".

---

## 10. Comandos úteis

|Para quê|Comando|
|---|---|
|Arrancar tudo|`docker compose up -d --build`|
|Ver o estado dos serviços|`docker compose ps`|
|Parar tudo (sem apagar dados)|`docker compose stop`|
|Parar e remover os contentores (os dados ficam guardados)|`docker compose down`|
|Reiniciar só a app web (após mudar `config.py`)|`docker compose restart web`|
|Ver os registos de um serviço|`docker compose logs -f telegraf` (ou `web`, `mosquitto`…)|
|Ligar o simulador|`docker compose --profile teste up -d`|
|Desligar o simulador|`docker compose stop simulador`|
|Ver os measurements|`docker compose exec influxdb influx -database sensores -execute "SHOW MEASUREMENTS"`|
|Limpar a base de dados|ver secção 6|

---

## 11. Problemas comuns

|Sintoma|Causa provável|Solução|
|---|---|---|
|`docker` não é reconhecido / erro de ligação|Docker Desktop fechado|Abrir o Docker Desktop e esperar pelo "Engine running"|
|Erro "port is already allocated"|Outro programa ou outro projeto Docker já usa a porta|`docker compose down` na pasta antiga, ou fechar o outro programa|
|Serial Monitor: `falhou (estado -2)`|IP errado no `config.h`, Mosquitto desligado ou firewall|Confirmar o IP com `ipconfig`, `docker compose ps`, regra da firewall (7.2)|
|ESP não liga ao Wi-Fi|Rede de 5 GHz ou password errada|Hotspot em 2,4 GHz ("Maximizar compatibilidade") e confirmar o `config.h`|
|App web diz "Offline"|Não chegam dados há mais de 60 s|Ver o Serial Monitor e o MQTT Explorer; confirmar que o Telegraf corre (`docker compose logs telegraf`)|
|Grafana / app sem dados, mas o MQTT Explorer mostra mensagens|Telegraf não está a gravar|`docker compose logs telegraf`; confirmar que a base `sensores` existe (secção 6, passo 2)|
|Dados de teste misturados com os reais|Simulador ligado|`docker compose stop simulador` e limpar a base de dados|
|Página não abre a partir de outro PC|Redes diferentes ou firewall|Mesma rede ou Tailscale; permitir a porta 8080/3000 na firewall, se necessário|