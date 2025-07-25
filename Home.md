# Projeto SenseClima com Integração Node-RED

## Resumo
Este projeto consiste num sistema embarcado de monitoramento ambiental com comunicação remota via MQTT e foco em baixo consumo de energia. O dispositivo, desenvolvido com o microcontrolador iMCP HTNB32L (NB-IoT), mede temperatura e umidade com o sensor DHT22. Os dados são processados e visualizados num dashboard interativo em **Node-RED**, que também permite o controlo remoto do dispositivo.

## 1. Introdução
O monitoramento contínuo de variáveis ambientais é essencial em diversas áreas, como agricultura, meteorologia e automação. O avanço de dispositivos de Internet das Coisas (IoT) viabiliza a criação de sistemas compactos e autônomos. Neste contexto, o SenseClima foi idealizado para operar com mínima intervenção, fornecendo dados do ambiente por longos períodos.

Para facilitar a visualização e o controlo dos dados coletados, o sistema integra a plataforma **Node-RED**. Ela atua como uma ponte entre o dispositivo e o utilizador final, oferecendo um dashboard dinâmico e em tempo real, eliminando a necessidade de desenvolver uma aplicação web complexa do zero. A proposta visa conciliar robustez, simplicidade de implantação e eficiência energética.

## 2. Arquitetura do Sistema
A arquitetura foi dividida em três camadas principais: o dispositivo de campo (hardware), a comunicação (MQTT) e a plataforma de visualização e controlo (Node-RED).

### 2.1. Hardware do Sistema
O projeto do SenseClima foi concebido sobre uma base de componentes otimizados para consumo energético.
* **Microcontrolador:** iMCP HTNB32L com NB-IoT integrado.
* **Sensor ambiental:** DHT22 (temperatura e umidade).
* **Fonte de alimentação:** Bateria Li-Ion 3.7 V.


*[Figura 1: Diagrama de conexão física com o sensor DHT22]*

### 2.2. Conectividade e Comunicação
A comunicação é realizada via MQTT sobre a rede NB-IoT.
* **Tópicos de Publicação:**
    * `hana/externo/senseclima/02/temperature`
    * `hana/externo/senseclima/02/humidity`
* **Tópico de Subscrição:**
    * `hana/externo/senseclima/02/interval` (O dispositivo ouve este tópico para receber novos valores de intervalo).

*[Figura 2: Fluxo de comunicação MQTT entre o dispositivo, broker e Node-RED]*

### 2.3. Plataforma de Visualização e Controlo (Node-RED)
O Node-RED, rodando num servidor, é o cérebro da operação no lado do servidor. Ele conecta-se ao mesmo broker MQTT que o dispositivo para receber dados e enviar comandos.
* **Recepção e Processamento de Dados:** Subscreve aos tópicos de telemetria e formata os dados para exibição.
* **Visualização:** Utiliza o módulo `node-red-dashboard` para criar uma interface web com medidores e gráficos.
* **Controlo Remoto:** Permite ao utilizador publicar uma nova mensagem no tópico de controlo para ajustar o ciclo de leitura do dispositivo.

## 3. Arquitetura de Software (Firmware)
O firmware foi desenvolvido de forma modular, utilizando linguagem C sobre o sistema operacional FreeRTOS. A estrutura do projeto segue o padrão:

```
├── Firmware/
│   ├── Applications/
│   │   └── SenseClima/      # Contém todo o código-fonte da nossa aplicação SenseClima
│   │       ├── Inc/         # Arquivos de cabeçalho (.h)
│   │       │   ├── HT_BSP_Custom.h
│   │       │   ├── HT_DHT22.h
│   │       │   ├── HT_GPIO_Api.h
│   │       │   ├── HT_MQTT_Api.h
│   │       │   ├── HT_Peripheral_Config.h
│   │       │   ├── HT_SenseClima.h
│   │       │   └── main.h
│   │       ├── Src/         # Arquivos-fonte (.c)
│   │       │   ├── HT_BSP_Custom.c
│   │       │   ├── HT_DHT22.c
│   │       │   ├── HT_GPIO_Api.c
│   │       │   ├── HT_MQTT_Api.c
│   │       │   ├── HT_SenseClima.c
│   │       │   └── main.c
│   │       └── Makefile
│   └── SDK/                 # O Kit de Desenvolvimento de Software (SDK) do fabricante
│       └── ...
```

## 4. Descrição dos Módulos

### 4.1. Módulo do Sensor DHT22 (`HT_DHT22.c/.h`)
Responsável pela leitura dos dados ambientais, controlando o protocolo proprietário do sensor e validando os dados por checksum. Em caso de falha, publica "NaN" via MQTT.

*[Figura 3: Diagrama de comunicação com o DHT22]*

### 4.2. Módulo de GPIO (`HT_GPIO_Api.c/.h`)
Provê abstração para controlo de pinos digitais, incluindo inicialização, escrita, leitura e uso como fonte de despertar (wakeup source).

### 4.3. Módulo MQTT (`HT_MQTT_Api.c/.h`)
Gere toda a comunicação com o broker MQTT, incluindo conexão, publicação, subscrição e tratamento de mensagens recebidas via callbacks.

### 4.4. Módulo BSP Personalizado (`HT_BSP_Custom.c/.h`)
O Board Support Package configura o ambiente de execução, realizando a inicialização de clocks, periféricos, console UART e carregamento de parâmetros salvos em memória flash.

### 4.5. Módulo Principal da Aplicação (`HT_SenseClima.c/.h`)
Organiza a lógica de operação, gere as tarefas, publica os dados, implementa a máquina de estados e controla o modo de sono profundo.

### 4.6. Arquivo de Entrada Principal (`main.c/.h`)
Ponto de entrada do firmware. Inicializa todos os módulos, configura a rede NB-IoT e dá início à execução da tarefa principal (`HT_SenseClimaTask`).

### 4.7. Fluxo de Lógica no Node-RED
O fluxo no Node-RED é a contraparte do firmware no servidor. Ele é composto por:
* **Nós `MQTT In`:** Conectados aos tópicos de temperatura e umidade para receber os dados.
* **Nós `Function`:** Processam os dados recebidos (ex: convertem string para número).
* **Nós de Dashboard (`Gauge`, `Chart`):** Exibem os dados em tempo real e em gráficos de histórico.
* **Nós de Controlo (`Text Input`, `MQTT Out`):** Capturam a entrada do utilizador para o novo intervalo e publicam no tópico de controlo.

*[Figura 4: Terminal MQTT com publicações ao vivo e fluxo do Node-RED]*

## 5. Processo de Desenvolvimento e Prototipagem

### 5.1. Uso do ESP32 para Validação Inicial
Antes de migrar o desenvolvimento para o hardware final (iMCP HTNB32L), foi utilizada uma placa de desenvolvimento **ESP32** para a prototipagem e validação inicial das funcionalidades core do projeto.

A escolha do ESP32 para esta fase se deu pelos seguintes motivos:
* **Familiaridade e Agilidade:** A vasta documentação, o grande número de bibliotecas prontas (especialmente para o sensor DHT22 e para o protocolo MQTT sobre Wi-Fi) e a familiaridade prévia com o ambiente de desenvolvimento (Arduino IDE / PlatformIO) permitiram um desenvolvimento rápido.
* **Validação Rápida da Lógica:** Foi possível validar de forma isolada e eficiente a lógica de leitura do sensor, o tratamento dos dados e a comunicação com o broker MQTT, garantindo que o fluxo de dados principal estava correto antes de lidar com as complexidades da rede NB-IoT e do SDK específico do iMCP.
* **Foco Sequencial:** Essa abordagem permitiu dividir o projeto em duas grandes etapas:
    1.  **Prova de Conceito (ESP32):** Garantir que a leitura do sensor e a publicação MQTT funcionavam como esperado.
    2.  **Implementação Final (iMCP HTNB32L):** Portar a lógica validada e focar nos desafios específicos da nova plataforma.

### 5.2. Criação de Placa Dedicada
Após a validação da lógica, o passo seguinte foi criar um hardware mais permanente e compacto. Para isso, foi desenvolvida uma **placa dedicada, soldada manualmente numa placa universal**, integrando todos os componentes necessários para uma operação autônoma.

A placa customizada inclui:
* O microcontrolador **iMCP HTNB32L**.
* O sensor de temperatura e umidade **DHT22**.
* Um suporte para **bateria 18650**, garantindo longa autonomia.
* Um **conversor serial-USB**, para facilitar a programação e a depuração do firmware.

Esta etapa foi crucial para:
* **Robustez:** Substituir as conexões voláteis de uma protoboard por soldas permanentes, criando um protótipo físico muito mais confiável.
* **Compactação:** Montar todos os componentes num formato reduzido, mais próximo de um produto final.
* **Validação do Hardware:** Testar na prática o circuito completo, incluindo a gestão de energia e a comunicação, num ambiente customizado.

*[Imagem da placa universal soldada com o iMCP HTNB32L]*
**Figura: Protótipo do SenseClima em placa universal.**

Essa estratégia de prototipagem (ESP32 -> Placa Universal -> PCB Final) acelerou o desenvolvimento e reduziu os riscos, permitindo que os problemas fossem resolvidos em etapas bem definidas.

## 6. Estratégias de Baixo Consumo
Um dos principais desafios foi maximizar a autonomia do dispositivo operando com bateria. Para isso, foram adotadas as seguintes estratégias:
* Modo de sono profundo (hibernate) entre ciclos de leitura.
* Temporizador interno (RTC) para agendamento da próxima execução.
* Redução da frequência de operação do sistema quando ocioso.
* Reconexão condicional à rede MQTT apenas quando necessário.

*[Figura 5: Consumo de corrente em modo de baixo consumo]*

## 7. Resultados Obtidos
Após testes em bancada e campo, os principais resultados observados foram:
* Transmissão confiável via MQTT em intervalos definidos.
* Estabilidade do sistema mesmo após longos períodos de operação contínua.
* Controlo remoto funcional do intervalo de leitura através do dashboard Node-RED.

*[Figura 6: Gráfico de dados recebidos no broker / Dashboard do Node-RED]*

## 8. Conclusão
O projeto SenseClima demonstrou ser uma solução viável e eficiente para monitoramento de variáveis do ambiente em cenários IoT. A combinação de sensores, comunicação em rede e técnicas de economia de energia, aliada a uma plataforma de visualização flexível como o Node-RED, resultou em um dispositivo compacto, confiável e de fácil manutenção.

Sua arquitetura modular também o torna flexível para expansões futuras.

## 9. Trabalhos Futuros
Entre as melhorias planeadas, destacam-se:
* Otimização avançada dos algoritmos de economia de energia.
* Implementação de um sistema de alertas e notificações no Node-RED (ex: via e-mail ou Telegram).
* Integração com sistemas de armazenamento de dados, como InfluxDB, para análise histórica.
* Adição de novos sensores ou integração com painéis solares para autonomia total.
