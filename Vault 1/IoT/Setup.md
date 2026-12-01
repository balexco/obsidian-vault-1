Comecem cedo: assim os gráficos já têm meia hora de dados reais quando apresentarem.

1. **Hotspot:** ligar o hotspot do telemóvel da Sofia. No iPhone, ativar **Maximizar compatibilidade**, porque o ESP só funciona em 2,4 GHz.
2. **PC ao hotspot:** ligar o PC ao mesmo hotspot e ver o IP:

```
ipconfig
```

Procurar o **Endereço IPv4** do adaptador Wi-Fi (ex.: `172.20.10.3`).

3. **IP do ESP:**

- Se o IP for diferente do que está em `DormIoT_PlataformIO/include/config.h` (`MQTT_SERVER`), mudar a linha para o novo IP e fazer **Upload** pelo PlatformIO.
- Se for igual, basta ligar o ESP.

5. **Docker:** abrir o Docker Desktop e esperar por "Engine running". No terminal da pasta `Projeto`:

```
docker compose up -d
docker compose ps
```

Todos os serviços devem estar "running".

5. **ESP ligado ao servidor:** no Serial Monitor do PlatformIO (115200) deve aparecer `A ligar ao broker MQTT ... ligado!` e, de 5 em 5 segundos, uma linha com `MQTT=OK`.
6. **Dados a chegar:**

- App web (`localhost:8080`): "Online" e valores reais.
- Grafana (`localhost:3000`): painéis com valores.
- Node-RED (`localhost:1880`): nós MQTT "connected".

8. **Teste do botão:** carregar no botão. O LED acende 3 segundos e o relatório chega ao Telegram.
9. **Opcional, limpar os dados de testes antigos:** só se houver dados estranhos dos testes que baralhem os gráficos. Apaga tudo o que está no bucket `sono`:

```
docker compose exec influxdb influx delete --bucket sono --org DormIoT --token 123iot123 --start 1970-01-01T00:00:00Z --stop 2100-01-01T00:00:00Z
```