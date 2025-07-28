# Projeto SenseClima: Monitoramento Ambiental com NB-IoT

## Resumo
Este projeto detalha a implementação de um sistema embarcado para monitoramento ambiental, baseado no microcontrolador iMCP HTNB32L. O dispositivo coleta dados de temperatura e umidade do sensor DHT22, transmite-os via MQTT sobre a rede NB-IoT e implementa uma robusta estratégia de baixo consumo de energia para garantir longa autonomia de bateria. A arquitetura de software, construída sobre um RTOS, é modular e reage a eventos, permitindo o controle remoto do intervalo de medição, o que demonstra uma solução completa e eficiente para aplicações de Internet das Coisas (IoT).

## 1. Introdução
A crescente demanda por dados ambientais em tempo real para aplicações em agronegócio, cidades inteligentes e meteorologia exige dispositivos de campo que sejam autônomos, confiáveis e de baixo custo. O projeto SenseClima foi desenvolvido para atender a essa necessidade, criando um nó sensor capaz de operar em locais remotos por longos períodos, aproveitando a cobertura e a eficiência energética da rede NB-IoT. A solução foca na captura precisa de dados, na transmissão segura via protocolo MQTT e, crucialmente, na otimização do consumo de energia para maximizar a vida útil da bateria.

## 2. Arquitetura do Sistema
A arquitetura do projeto é dividida em três camadas fundamentais: o dispositivo de campo (hardware), o protocolo de comunicação (MQTT) e a plataforma de backend para visualização e controle (ex: Node-RED).

### 2.1. Hardware do Sistema
O núcleo do hardware foi selecionado para otimizar a relação entre performance e consumo.
* **Microcontrolador:** iMCP HTNB32L, que integra um processador ARM e um modem celular NB-IoT.
* **Sensor Ambiental:** DHT22, responsável pela medição de temperatura e umidade.
* **Fonte de Alimentação:** Sistema alimentado por bateria, projetado para longa duração.

<img width="986" height="239" alt="image" src="https://github.com/user-attachments/assets/96e5f9a9-e88f-46a3-beea-847435d66228" />

*[Figura 1: Diagrama de blocos do hardware SenseClima]*

### 2.2. Conectividade e Comunicação
A comunicação de dados é realizada utilizando o protocolo MQTT, padrão para IoT, sobre a infraestrutura da rede NB-IoT.
* **Broker MQTT:** `test.mosquitto.org` (utilizado como endpoint para desenvolvimento).
* **Tópicos de Publicação de Dados (Telemetria):**
    * `hana/externo/senseclima/02/temperature`
    * `hana/externo/senseclima/02/humidity`
* **Tópico de Subscrição (Comando e Controle):**
    * `hana/externo/senseclima/02/interval` (Utilizado para receber, remotamente, o novo intervalo de medição).

<img width="553" height="347" alt="image" src="https://github.com/user-attachments/assets/e2cfd6c8-9af6-4de3-ba06-ea7c60d69aba" />
*[Figura 2: Diagrama do fluxo de comunicação do dispositivo até a plataforma de visualização]*

## 3. Arquitetura de Software (Firmware)
O firmware foi desenvolvido em Linguagem C, utilizando o sistema operacional de tempo real (RTOS) FreeRTOS e o SDK do fabricante. A estrutura de arquivos é modular, separando as responsabilidades.

```
├── Applications/
│   └── SenseClima/
│       ├── Inc/                  # Arquivos de cabeçalho (.h)
│       │   ├── HT_SenseClima.h   # Funções e tipos da aplicação principal
│       │   └── main.h            # Funções e tipos do ponto de entrada
│       └── Src/                  # Arquivos-fonte (.c)
│           ├── HT_SenseClima.c   # Lógica da máquina de estados, tarefas e MQTT
│           └── main.c            # Inicialização do sistema, RTOS e rede NB-IoT
└── SDK/
    └── ...                     # Drivers e bibliotecas do fabricante
```

## 4. Descrição dos Módulos

### 4.1. Módulo de Inicialização (`main.c`)
Este é o ponto de entrada do firmware. Suas principais funções são:
* Inicializar o hardware da placa (BSP) e o kernel do RTOS.
* Criar a tarefa principal da aplicação (`HT_MQTTExampleTask`).
* Configurar a conexão com a operadora de celular, definindo a APN (`HT_SetConnectioParameters`).
* Implementar o *callback* `registerPSUrcCallback` para tratar eventos assíncronos da rede (ex: SIM Card pronto, rede ativada).
* Aguardar a confirmação de que a rede está ativa e com IP válido antes de passar o controle para a aplicação principal.

### 4.2. Módulo da Aplicação (`HT_SenseClima.c`)
Este módulo contém a lógica de negócio do SenseClima.
* Implementa a máquina de estados que gerencia o ciclo de operação (ex: `HT_Fsm`).
* Cria e gerencia as tarefas do RTOS, como `HT_DhtThread` para a leitura do sensor e `HT_YieldThread` para o processamento em background do MQTT.
* Realiza a conexão com o broker MQTT e a subscrição no tópico de controle.
* A tarefa principal (`HT_DhtThread`) executa o ciclo de ler o sensor, publicar os dados e acionar o modo de hibernação.
* Processa os comandos recebidos para alterar o intervalo de medição através da função `interval_manager`.

## 5. Processo de Desenvolvimento e Prototipagem

### 5.1. Validação de Conceito com ESP32
Para acelerar o desenvolvimento e validar os componentes principais de forma isolada, uma fase inicial de prototipagem foi realizada com uma placa **ESP32**. Esta etapa permitiu testar de forma isolada e rápida:
* A interface com o sensor **DHT22**, garantindo a correta leitura dos dados.
* A comunicação com o broker **MQTT** via Wi-Fi, validando o fluxo de publicação dos dados.

Essa abordagem garantiu que a lógica de negócio estava funcional antes de ser portada para o ambiente do iMCP HTNB32L, que possui um SDK e uma camada de rede mais complexos.

### 5.2. Montagem do Protótipo em Placa Universal
Após a validação da lógica, foi montado um protótipo físico robusto em uma **placa padrão universal soldada manually**. Esta placa integrou o iMCP HTNB32L, o sensor DHT22 e os componentes de alimentação, criando uma unidade de teste confiável e compacta, essencial para a fase de depuração do firmware e validação do hardware.

![Imagem do WhatsApp de 2025-07-24 à(s) 20 32 57_6b072907](https://github.com/user-attachments/assets/6eb56a73-5e31-42ff-b458-b3bea1421dca)
*[Figura 3: Imagem do protótipo físico montado em placa universal]*

## 6. Estratégias de Baixo Consumo
A autonomia da bateria é um requisito fundamental. O firmware implementa as seguintes técnicas para minimizar o consumo de energia:
* **Modo de Hibernação:** Entre os ciclos de medição e envio, o dispositivo entra no modo de sono profundo (`SLP_HIB_STATE`), desligando a maioria dos periféricos e o processador. A função `sleepWithMode` é central para esta estratégia.
* **Despertar com RTC:** O microcontrolador é despertado da hibernação por um temporizador de hardware (RTC - Real-Time Clock), configurado com o valor de `interval_ms`. Esta é a forma mais eficiente de implementar ciclos de sono programados.
* **Gerenciamento de Tarefas:** Tarefas de background, como a `HT_YieldThread` do MQTT, são finalizadas antes de entrar em modo de sono para evitar consumo desnecessário.

## 7. Resultados Obtidos
A implementação e os testes do protótipo confirmaram o sucesso do projeto:
* O dispositivo transmite os dados de temperatura e umidade para o broker MQTT de forma estável e confiável.
* O controle remoto do intervalo de medição foi validado com sucesso.
* O consumo de energia no modo de hibernação é extremamente baixo, projetando uma longa vida útil para a bateria.

<img width="434" height="328" alt="image" src="https://github.com/user-attachments/assets/d454d158-8dfe-44c9-a139-f8c52ccf7c20" />
*[Figura 4: Gráfico de temperatura exibido em um dashboard, alimentado pelos dados do SenseClima]*

## 8. Conclusão
O projeto SenseClima resultou em uma solução de IoT completa e funcional, demonstrando a viabilidade do uso do iMCP HTNB32L para monitoramento ambiental remoto. A arquitetura de software modular, o processo de desenvolvimento iterativo e a implementação cuidadosa das estratégias de baixo consumo resultaram em um sistema robusto, eficiente e pronto para aplicações no mundo real.

## 9. Anexo: Código-Chave da Aplicação (HTNB32L)
Abaixo, um trecho do módulo `HT_SenseClima.c` que ilustra a lógica da tarefa principal, responsável por ler o sensor, publicar os dados e iniciar o modo de hibernação.

```c
static void HT_DhtThread(void *arg) {
    float temp, humi;
    char tempString[10], humString[10];
    int count = 0;
    int attempt = 0;

    while (1)
    {
        int dht_status = DHT22_Read(&temp, &humi);
        
        // Se houver muitas falhas, reporta erro e hiberna
        if(attempt > 60){
            printf("\nDht com problemas\n");
            // ... (lógica para publicar "error" via MQTT)
            sleepWithMode(SLP_HIB_STATE);
        }
        
        // Após 10 leituras com sucesso, publica e hiberna
        if(count >= 10) {
            printf("\ntemp %s*C | hum %s %%\n", tempString, humString);

            // ... (lógica para garantir conexão e publicar tempString e humString)

            printf("\nProcesso para deep sleep\n");
            sleepWithMode(SLP_HIB_STATE);
        }
        
        if(dht_status == 0){
            sprintf(tempString, "%d.%d", ((int)(temp*10))/10, ((int)(temp*10))%10);
            sprintf(humString, "%d.%d", ((int)(humi*10))/10, ((int)(humi*10))%10);
            count++;
        }

        attempt++; 
        osDelay(1000);
    }
}
