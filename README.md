# 📡 IoT Vinheria Agnelo – ESP32 + FIWARE

Este projeto implementa uma solução **IoT** utilizando **ESP32**, sensores de ambiente e integração com a arquitetura **FIWARE**.

Ele faz a leitura de:

* 🌡️ **Temperatura e Umidade** (sensor **DHT11**)
* 💡 **Luminosidade** (sensor **LDR**)
* 🖥️ Exibe informações em um **LCD I2C (16x2)**

Os dados coletados são enviados via **MQTT** para um **IoT Agent**, processados pelo **Orion Context Broker** e podem ser acessados ou integrados com outros sistemas.

---

## 📂 Estrutura do Projeto

```
.
├── src/
│   └── main.cpp        # Código principal do ESP32
├── docker-compose.yml  # Infraestrutura FIWARE (MQTT, Orion, IoT Agent, STH-Comet)
├── postman_collection/ # Collection para configurar e testar o ambiente
└── README.md
```

---

## ⚙️ Tecnologias Utilizadas

* **ESP32 DevKit** + **PlatformIO** (VSCode)
* **Wokwi** (simulação do hardware)
* **FIWARE Components**:

  * **Mosquitto** (broker MQTT)
  * **IoT Agent**
  * **Orion Context Broker**
  * **STH-Comet** (persistência de históricos)
* **Arduino Libraries**:

  * `WiFi.h`
  * `PubSubClient.h`
  * `ArduinoJson.h` (v7)
  * `DHT.h`
  * `LiquidCrystal_I2C.h`

---

## 🛠️ Como Rodar

### 0. Simulação no Wokwi

* Link para o Wokwi: [Projeto](https://wokwi.com/projects/443110789461533697)

### 1. Simulação no Wokwi + PlatformIO

* Abra o projeto no **VSCode** com a extensão **PlatformIO** instalada.
* Configure a simulação no **Wokwi** com ESP32 + DHT22 + LDR + LCD I2C.
* Compile e rode o projeto.

> O ESP32 conecta ao Wi-Fi (rede Wokwi), lê os sensores e envia os dados via MQTT.

---

### 2. Subindo a Infra no Docker

Na raiz do projeto:

```bash
docker-compose up -d
```

Serviços disponíveis:

* Mosquitto MQTT → `localhost:1883`
* Orion Context Broker → `localhost:1026`
* IoT Agent → `localhost:4041`
* STH-Comet → `localhost:8666`

---

### 3. Configuração no Postman

* Importe a collection disponível em `postman_collection/`.
* Configure os dispositivos no IoT Agent.
* Teste a publicação e leitura dos dados no Orion.

---

## 💻 Comandos Executados na Máquina Ubuntu

```bash
sudo su
apt update
apt-get update
apt install docker.io
apt install docker-compose
exit
git clone https://github.com/TechVerseFiap/CP04.VinheriaAgnelo.Edge.git
cd CP05.VinheriaAgnelo.Edge
sudo docker-compose up -d
sudo docker ps
```

---

## 📡 Fluxo de Dados

1. **ESP32** coleta dados (luminosidade, umidade, temperatura).
2. Dados são enviados como JSON via **MQTT**:

   ```json
   {
     "luminosity": 45,
     "humidity": 55,
     "temperature": 22.3
   }
   ```
3. **IoT Agent** recebe e transforma em entidades FIWARE.
4. **Orion Context Broker** gerencia o contexto.
5. **STH-Comet** persiste séries temporais.
6. Dados podem ser consultados ou integrados com outros serviços.

---

## 📸 Exemplo de Saída no LCD

* “Ambiente muito CLARO”
* “Umidade ALTA: 80%”
* “Temp. OK: 22°C”

---

## 🔧 Variáveis de Configuração

Para adaptar o código `src/main.cpp` a diferentes **redes Wi-Fi**, **servidores MQTT** e **ambientes FIWARE**, é necessário ajustar as variáveis abaixo.

### 🌐 Configurações de Rede Wi-Fi

```cpp
char SSID[] = "Wokwi-GUEST";  // Nome da rede Wi-Fi
char PASSWORD[] = "";          // Senha da rede (caso exista)
```

> 🔹 Altere para o **SSID** e **senha** da rede desejada.
> 🔹 Em simulações Wokwi, use `"Wokwi-GUEST"` sem senha.
> 🔹 Em rede local, insira o nome e senha reais da conexão.

---

### 📡 Configurações do Servidor MQTT / FIWARE

```cpp
#define TOPIC_SUBSCRIBE "/TEF/vinheria001/cmd"           // Tópico de comandos
#define TOPIC_PUBLISH "/TEF/vinheria001/attrs/jsonObject" // Tópico de envio de dados

#define ID_MQTT "fiware_001"  // ID único do dispositivo MQTT

const char *BROKER_MQTT = "localhost";  // Endereço do broker MQTT
const int BROKER_PORT = 1883;           // Porta do broker MQTT
```

> 🔹 **BROKER_MQTT:**
>
> * `"localhost"` → quando o ESP32 e FIWARE estão na mesma máquina (simulação).
> * `"192.168.x.x"` → IP local do servidor Docker.
> * `"mqtt.seuservidor.com"` → broker remoto/nuvem.
>
> 🔹 **BROKER_PORT:** normalmente `1883`, mas pode variar.
> 🔹 **TOPIC_SUBSCRIBE / TOPIC_PUBLISH:** personalize conforme o identificador do seu dispositivo no IoT Agent.
>
> Exemplo:
>
> ```cpp
> #define TOPIC_SUBSCRIBE "/empresa001/sensorA/cmd"
> #define TOPIC_PUBLISH "/empresa001/sensorA/attrs/jsonObject"
> ```
>
> 🔹 **ID_MQTT:** deve ser **único por dispositivo**.
> Exemplo: `"vinheria_sensor01"`, `"fiware_temp02"`, etc.

---

### ⚙️ Parâmetros de Leitura e Intervalos

```cpp
const long applicationDelay = 1000;          // Intervalo entre leituras (ms)
const long displayIntervalDuration = 5000;   // Tempo de atualização do LCD (ms)
```

> 🔹 Ajuste conforme a frequência desejada:
>
> * `1000` → 1 leitura/segundo
> * `10000` → 1 leitura a cada 10 segundos

---

### 💡 Dicas de Deploy

| Cenário                             | Ajustes recomendados                                                                  |
| ----------------------------------- | ------------------------------------------------------------------------------------- |
| **Simulação Wokwi**                 | `SSID = "Wokwi-GUEST"`, `BROKER_MQTT = "localhost"`                                   |
| **Rede local com Docker**           | `SSID = "sua_rede"`, `PASSWORD = "sua_senha"`, `BROKER_MQTT = "IP_da_maquina_docker"` |
| **Deploy em nuvem (FIWARE remoto)** | `BROKER_MQTT = "endereco_publico_do_broker"`, `PORTA = 1883 ou 8883 (TLS)`            |

---

## 👤 Autores

* Lucas Perez Bonato - 565356
* Lucas dos Reis Aquino - 562414
* Eduarda de Castro Coutinho dos Santos - 562184
* Diogo Oliveira Lima - 562559
* Leandro Simoneli da Silva - 566539

---

Quer que eu gere também uma **versão simplificada** do README (com menos explicações técnicas) para colocar, por exemplo, no repositório público do GitHub ou na documentação de entrega acadêmica?
