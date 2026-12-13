# Sistema Inteligente de Segurança Residencial — Redes Convergentes

Projeto desenvolvido para a disciplina de **Redes Convergentes**, integrando **IoT (ESP32, MQTT/MQTT-SN e Home Assistant)**, **Monitoramento por Vídeo e Banco de Dados (CFTV e MySQL)**, **Telefonia IP (Asterisk, SIP, URA e TTS offline)** e **Infraestrutura de Rede Segura (VLANs, Docker, VPN e Failover 4G)** para proteção perimetral de uma residência em terreno de **360 m² (12 m × 30 m)**.

> 🎥 **Vídeo de Demonstração e Testes:** [Assista no YouTube](https://youtu.be/ZErbXfaUBTc)

---

## 🎯 Problema e Desafio Central

A residência está localizada no centro de um terreno com **corredores laterais de 1,5 m**, **portão frontal metálico** e **três árvores** (uma no jardim frontal e duas frutíferas nos fundos). O desafio central é:

1. **Detectar invasões reais no perímetro** sem gerar falsos positivos causados por **gatos**, **vento**, **galhos**, **folhas** ou **queda de frutos**.
2. **Dissuadir o invasor automaticamente** (refletores LED, mensagens de voz TTS e sirene 12V).
3. **Continuar monitorando e registrando evidências** (imagens, vídeos e logs em MySQL) caso a dissuasão falhe.
4. **Notificar o proprietário** via chamada telefônica interativa (SIP/URA) e notificações push.
5. **Garantir continuidade operacional** mesmo diante de queda de energia elétrica ou indisponibilidade da internet fixa.

---

## 👥 Equipe e Divisão de Módulos

| Integrante | Módulo / Responsabilidade | Tecnologias Principais |
| :--- | :--- | :--- |
| **Hugo Antônio Fernandes dos Santos** | **Integrante 1 — IoT, Sensoriamento e Automação** | ESP32, ESPHome, IVP 3000 OD, Sensor Magnético, MQTT/MQTT-SN, Home Assistant |
| **João Victor Coelho Trigueiro** | **Integrante 2 — Vídeo, Armazenamento e Banco de Dados** | Câmeras IP PoE, RTSP/ONVIF, H.265, HD CFTV 1 TB, MySQL |
| **Miqueas Gabriel Nascimento da Silva** | **Integrante 3 — Telefonia IP, Dissuasão por Voz e Notificação** | Asterisk (PJSIP), Cornetas IP PoE, TTS Offline, URA, Softphone SIP |
| **Luis Henrike Marinho da Costa** | **Integrante 4 — Infraestrutura de Rede, Containers e Segurança** | Ubuntu Server, Docker, Switch PoE+, VLANs 802.1Q, Dual-WAN/4G, VPN, Nobreak |

---

## 🏗️ Arquitetura do Módulo IoT (Integrante 1 — Hugo Antônio)

A camada de IoT é responsável pela detecção física no perímetro, filtragem inicial de eventos e acionamento local dos atuadores de iluminação e alarme.

> 📁 **Diagramas disponíveis no repositório:**
> - `planta_integrante1_IoT.png` — Planta baixa com posicionamento dos sensores (S1–S4, M1), nós ESP32 (N1–N2), relés (R1–R3), refletores (L1–L2), sirene (SI) e bateria 12V.
> - `arquitetura_iot_hugo.png` — Fluxograma completo de entradas, processamento, filtragem em 3 camadas, saídas e integração com a equipe.

### 🛡️ Filtragem de Falsos Positivos em 3 Camadas

1. **Camada 1 — Hardware (`IVP 3000 OD`):** Sensores externos com dupla tecnologia (**PIR + Micro-ondas**), proteção **IP65** e filtro **Pet Immune** para ignorar a circulação de gatos e variações ambientais.
2. **Camada 2 — Firmware (`ESPHome` nos ESP32):** Filtro temporal de retenção **`delayed_off: 2000ms`** aplicado nos pinos GPIO para suavizar oscilações rápidas provocadas por vento, galhos e folhas.
3. **Camada 3 — Software (`Home Assistant`):** Regras de automação que correlacionam os eventos dos sensores físicos com a confirmação visual das câmeras IP (ou abertura do portão) antes de validar a intrusão.

---

## 📡 Árvore de Tópicos MQTT e Payloads

Toda a comunicação IoT utiliza o prefixo hierárquico `residencia/seguranca/` na **VLAN 20 (`192.168.20.0/24`)**:

| Tópico MQTT | Origem / Destino | Payload | Função |
| :--- | :--- | :--- | :--- |
| `residencia/seguranca/sensores/portao/state` | Sensor Magnético (M1) | `OPEN` / `CLOSED` | Status do portão metálico |
| `residencia/seguranca/sensores/zona_frente/state` | IVP 3000 OD Frente (S1) | `ON` / `OFF` | Presença no jardim frontal |
| `residencia/seguranca/sensores/corredor_esq/state` | IVP 3000 OD Esq. (S2) | `ON` / `OFF` | Presença no corredor esquerdo (1,5 m) |
| `residencia/seguranca/sensores/corredor_dir/state` | IVP 3000 OD Dir. (S3) | `ON` / `OFF` | Presença no corredor direito (1,5 m) |
| `residencia/seguranca/sensores/fundos/state` | IVP 3000 OD Fundos (S4) | `ON` / `OFF` | Presença sob as árvores dos fundos |
| `residencia/seguranca/atuadores/refletor_frente/command` | Relé Refletor Frontal (R1) | `ON` / `OFF` | Comando do refletor LED 50W frontal |
| `residencia/seguranca/atuadores/refletor_fundos/command` | Relé Refletor Fundos (R2) | `ON` / `OFF` | Comando do refletor LED 50W dos fundos |
| `residencia/seguranca/atuadores/sirene/command` | Relé Sirene 12V (R3) | `ON` / `OFF` | Comando da sirene 120 dB |
| `residencia/seguranca/evento/alarme_disparado` | Home Assistant | JSON (`zona`, `estado`, `timestamp`) | Evento consolidado de disparo |
| `residencia/seguranca/nos/+/availability` | ESP32 e Relés (LWT) | `online` / `offline` | Monitoramento de disponibilidade |

---

## 🔌 Pinagem GPIO dos Nós ESP32

| Nó ESP32 | Pino GPIO | Sensor Conectado | Configuração no ESPHome |
| :--- | :--- | :--- | :--- |
| **ESP32 Node 1** | `GPIO 14` | Sensor Magnético Portão (M1) | `INPUT_PULLUP`, invertido |
| **ESP32 Node 1** | `GPIO 27` | IVP 3000 OD Frente (S1) | `INPUT`, filtro `delayed_off: 2000ms` |
| **ESP32 Node 1** | `GPIO 26` | IVP 3000 OD Corredor Esq. (S2) | `INPUT`, filtro `delayed_off: 2000ms` |
| **ESP32 Node 2** | `GPIO 27` | IVP 3000 OD Corredor Dir. (S3) | `INPUT`, filtro `delayed_off: 2000ms` |
| **ESP32 Node 2** | `GPIO 26` | IVP 3000 OD Fundos (S4) | `INPUT`, filtro `delayed_off: 2000ms` |

---

## 💰 Hardware e Orçamento do Módulo IoT

| Componente / Especificação | Qtd | Preço Unit. (R$) | Total (R$) |
| :--- | :---: | :---: | :---: |
| Sensor IVP 3000 OD (Dupla Tecnologia + Pet Immune + IP65) | 4x | R$ 220,00 | R$ 880,00 |
| Sensor Magnético Blindado de sobrepor para portão metálico | 1x | R$ 45,00 | R$ 45,00 |
| Microcontrolador ESP32 + Caixa Hermética IP65 | 2x | R$ 45,00 | R$ 90,00 |
| Relé Inteligente Wi-Fi local (Shelly 1 / Sonoff Basic — ESPHome) | 3x | R$ 60,00 | R$ 180,00 |
| Refletor LED Externo 50W IP66 (Frente e Fundos) | 2x | R$ 65,00 | R$ 130,00 |
| Sirene 12V 120 dB + Fonte Carregadora + Bateria 12V 7Ah | 1x | R$ 140,00 | R$ 140,00 |
| **TOTAL — ETAPA 1 (IoT)** | | | **R$ 1.465,00** |

* **Rede e Segurança:** Topologia estrela sem fio (Wi-Fi 2,4 GHz) na **VLAN 20 (`192.168.20.0/24`)** com reserva DHCP por MAC, roteamento inter-VLAN restrito ao servidor central (VLAN 10), sem saída direta para a internet, usando **MQTT sobre TLS (TCP 8883)** e **MQTT-SN (UDP 1884)**.
* **Contingência Elétrica:** Os ESP32, relés e sirene 12V são alimentados por fonte carregadora com bateria estacionária **12V 7Ah**, mantendo o funcionamento mesmo em queda de energia.

---

## 📂 Estrutura dos Arquivos

```text
├── README.md                        # Documentação geral do repositório
├── ha-config/                       # Diretório montado como volume (/config) do Home Assistant
│   ├── docker-compose.yml           # Definição do container Home Assistant
│   ├── configuration.yaml           # Entidades MQTT (sensores, refletores, sirene) e painel de alarme
│   └── automations.yaml             # Regras de automação standalone e disparo de alertas
├── esp32_node1.yaml                 # Firmware ESPHome — Nó 1 (Portão, Frente, Corredor Esq.)
├── esp32_node2.yaml                 # Firmware ESPHome — Nó 2 (Corredor Dir., Fundos)
├── planta_integrante1_IoT.png       # Planta baixa com disposição física e cabeamento IoT
├── arquitetura_iot_hugo.png         # Diagrama de arquitetura (Entradas, Processamento e Saídas)
└── planejamento_iot_hugo.pdf        # Especificação técnica e orçamento completo da etapa IoT
```

---

## 🚀 Como Executar a Simulação Local (Docker + Home Assistant + MQTT Explorer)

> 🎬 **Vídeo dos testes em execução:** [https://youtu.be/ZErbXfaUBTc](https://youtu.be/ZErbXfaUBTc)

### 1. Subir o Home Assistant via Docker Compose

Os arquivos de configuração e o `docker-compose.yml` já estão organizados dentro da pasta `ha-config/` na raiz do projeto:

```yaml
services:
  homeassistant:
    container_name: homeassistant
    image: ghcr.io/home-assistant/home-assistant:stable
    volumes:
      - ./:/config
    environment:
      - TZ=America/Sao_Paulo
    restart: unless-stopped
    network_mode: host
```

Entre no diretório `ha-config/` e inicie o container:

```bash
cd ha-config
docker compose up -d
```

*(Caso altere os arquivos `configuration.yaml` ou `automations.yaml`, reinicie o serviço com `docker compose restart` dentro de `ha-config/`.)*

Acesse **`http://localhost:8123`**, crie o usuário inicial e adicione a integração **MQTT** apontando para o broker utilizado na simulação (`broker.emqx.io`, porta `1883`).

### 2. Conectar o MQTT Explorer e Validar os Cenários

Conecte o **MQTT Explorer** ao mesmo broker (`mqtt://broker.emqx.io:1883`, sem TLS para simulação) e execute os testes:

1. **Normalização:** Publique `CLOSED` em `portao/state` e `OFF` nos 4 tópicos de sensores IVP.
2. **Prevenção de Falso Disparo (Alarme Desarmado):** Publique `ON` em `corredor_esq/state` — o sensor muda para *Detectado*, mas o alarme permanece *Desarmado* e a sirene não dispara.
3. **Disparo de Intrusão (Alarme Armado Ausente):** Arme o painel `Alarme Residencial` no modo *Armar ausente* e publique `OPEN` em `portao/state` ou `ON` em `zona_frente/state`.
   - O painel muda para **Acionado** (vermelho).
   - `Refletor Frente`, `Refletor Fundos` e `Sirene 12V` recebem `ON` automaticamente.
   - O Home Assistant exibe a notificação persistente `🚨 ALARME DISPARADO!` com a zona e o horário, além de publicar o evento JSON em `residencia/seguranca/evento/alarme_disparado`.
4. **Desarme Automático:** Ao clicar em **Desarmar**, todos os atuadores recebem `OFF` automaticamente.

---

## 🔗 Integração com os Demais Módulos da Equipe

| Módulo Conectado | Entradas recebidas pelo Módulo IoT | Saídas enviadas pelo Módulo IoT |
| :--- | :--- | :--- |
| **Integrante 2 (CFTV & MySQL)** | Confirmação visual de movimento das 4 câmeras IP PoE no Home Assistant | Dados de ocorrência (zona, horário, dispositivo, ações) para gravação e `INSERT` no MySQL (`3306`) |
| **Integrante 3 (Asterisk & SIP)** | Comandos DTMF da URA (manter ou silenciar sirene) e status da chamada | Gatilho com a zona invadida para reprodução **TTS** nas cornetas IP e chamada **SIP/URA** |
| **Integrante 4 (Rede & Docker)** | Containers Docker, Wi-Fi na **VLAN 20**, roteamento para VLAN 10, túnel **VPN** e nobreak | Tráfego **MQTT/MQTT-SN** (`8883`/`1884`) da VLAN 20 e status LWT dos nós IoT |
