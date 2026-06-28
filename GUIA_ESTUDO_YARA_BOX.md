# GUIA DE ESTUDO COMPLETO — YARA BOX
### Desafio Wara · Trilha Eletrônica e IoT · Raquel · 2026

> **Como usar:** Leia cada seção como se nunca tivesse visto o assunto. Depois feche e tente explicar em voz alta. Repita até conseguir sem travar.

---

## ÍNDICE

1. [O Problema Real e Por Que Importa](#1-o-problema-real)
2. [A Premissa Central — Modelo de Barreiras](#2-premissa-central)
3. [O ESP32-S3 — O Que É, Como Funciona](#3-esp32-s3)
4. [O STM32 — Por Que Não Só Mais um ESP?](#4-stm32)
5. [Como os Dois MCUs Conversam Entre Si](#5-comunicacao-dual-mcu)
6. [Os 7 Sensores — Por Que Cada Um Foi Escolhido](#6-sensores)
7. [Conectividade — Do Zero ao MQTT](#7-conectividade)
8. [Como 120 Unidades Operam Remotamente](#8-gestao-frota)
9. [OTA — Atualizar Firmware Sem Tocar o Dispositivo](#9-ota)
10. [Energia — LiFePO4 e DC Bus](#10-energia)
11. [Firmware — A Máquina de Estados](#11-firmware)
12. [BOM — Bill of Materials Justificado](#12-bom)
13. [Referências Científicas](#13-referencias)
14. [Perguntas Que Podem Te Fazer — Com Respostas](#14-perguntas)

---

## 1. O PROBLEMA REAL

### O que a Wara faz?
A Wara é uma empresa de AgTech (tecnologia para agronegócio). Ela fabrica o **Yara Box**: um equipamento instalado no campo, perto de bebedouros de gado, que trata água e monitora se ela está segura para os animais beberem.

### Por que água de gado é um problema de engenharia?
Um bovino adulto bebe **50 a 100 litros de água por dia**. Se essa água tiver qualidade ruim:
- O animal **reduz o consumo voluntariamente** (instinto de sobrevivência)
- Menos água → menos absorção de ração → **queda de 15–30% no ganho de peso**
- Água contaminada causa: **mastite** (infecção de úbere), diarreia, infecções intestinais, morte

Em uma operação com 70.000 cabeças, uma queda de 20% na produtividade representa **prejuízo de milhões de reais por ciclo de engorda**.

### As 6 Fazendas do Desafio
O desafio tem uma carteira de 6 fazendas, com fontes de água completamente diferentes:

| Fazenda | Fonte | Problema Principal | Bebedouros |
|---------|-------|-------------------|------------|
| F1 | Poço artesiano | pH fora do ideal, dureza alta | 120 |
| F2 | Rio (captação) | Turbidez alta, coliformes | 200 |
| F3 | Açude/represa | Turbidez, matéria orgânica, ferro | 200 |
| F4 | Poço raso | TDS alto, dureza | 250 |
| F5 | Córrego | Turbidez sazonal, E. coli | 300 |
| F6 | Poço profundo (salobro) | TDS muito alto, cloretos, sulfatos | 400 |
| **Total** | | | **1.470** |

> **Ponto-chave para a defesa:** "O hardware do Yara Box é **idêntico** em todas as fazendas. O que muda são os **limiares de alarme**, que são carregados via nuvem a partir do laudo de qualidade de cada fazenda."

### Por que 120 unidades e não 1.470?
Cada Yara Box tem vazão de **2.000 L/h**. Um bebedouro consome muito menos que isso. Então cada Yara Box **alimenta vários bebedouros** em paralelo. A conta fica ~12 bebedouros por unidade, daí ~120 unidades para 1.470 bebedouros.

---

## 2. PREMISSA CENTRAL — MODELO DE BARREIRAS MÚLTIPLAS

### O problema do E. coli
A pergunta mais difícil do projeto é: **como você sabe que a água está segura?**

A resposta óbvia seria: "mede o E. coli". Problema: o teste de E. coli requer **incubação bacteriológica de 24–48 horas em laboratório**. Você não consegue fazer isso em tempo real no campo.

### A solução — Planos de Segurança da Água (OMS/WHO)
A Organização Mundial da Saúde (OMS) publicou em 2004 os **Water Safety Plans** (Planos de Segurança da Água). A premissa é:

> Em vez de tentar medir o patógeno (impossível em tempo real), você valida **cada etapa do processo de tratamento**. Se todas as etapas estão funcionando simultaneamente, é estatisticamente impossível haver contaminação microbiológica na saída.

É como a indústria alimentícia usa o **HACCP** (Hazard Analysis and Critical Control Points — Análise de Perigos e Pontos Críticos de Controle): em vez de testar cada hambúrguer por salmonela, você garante que a temperatura de cozimento, a higiene das mãos e a cadeia do frio estão todas dentro dos padrões.

### Como o Yara Box aplica isso
O sistema monitora **6 barreiras físico-químicas**:

```
bool barreira_turb = (turbidez < 400);   // NTU — partículas em suspensão
bool barreira_ph   = (ph > 6.5 && ph < 8.5);  // faixa ideal para bovinos
bool barreira_tds  = (tds < 1000);       // mg/L — sais dissolvidos
bool barreira_orp  = (orp > 300);        // mV — desinfecção ativa
bool barreira_fluxo= (vazao > 0.5);      // L/min — filtro não obstruído
bool barreira_deltap=(deltap < 50);      // kPa — diferencial de pressão do filtro

// LÓGICA AND: TODAS as barreiras devem estar OK
bool agua_segura = barreira_turb && barreira_ph && barreira_tds
                   && barreira_orp && barreira_fluxo && barreira_deltap;

// Fail-safe: válvula normalmente fechada
digitalWrite(VALVULA_PIN, agua_segura ? HIGH : LOW);
```

### O que significa "fail-safe"?
**Fail-safe** = "falha de forma segura". Significa que o estado padrão do sistema é o estado **seguro**, e qualquer falha o mantém nesse estado.

Na prática: a **válvula é normalmente fechada** (NC — Normally Closed). Ela só abre quando **todas as 6 barreiras estão OK ao mesmo tempo**. Se qualquer barreira falhar, ou se o sensor apresentar defeito, ou se a comunicação for interrompida — a válvula **fecha automaticamente**.

Isso é fundamental: o sistema nunca "erra para o lado perigoso". Errar = fechar a válvula = o gado não bebe por um tempo (ruim, mas gerenciável). O contrário = deixar água contaminada passar = desastre.

---

## 3. O ESP32-S3 — O QUE É, COMO FUNCIONA

### O que é um MCU?
**MCU** = Microcontroller Unit (Unidade Microcontroladora). É um computador inteiro em um chip único, com:
- **CPU** (processador — executa o código)
- **RAM** (memória temporária — dados em uso)
- **Flash** (memória permanente — onde o firmware fica gravado)
- **GPIO** (General Purpose Input/Output — pinos que conectam sensores e atuadores)
- **Periféricos integrados** (ADC, UART, SPI, I2C, Wi-Fi, Bluetooth...)

Diferença entre MCU e computador normal: MCU é **otimizado para controle em tempo real**, consome muitíssimo menos energia, e roda sem sistema operacional completo (ou com um RTOS mínimo).

### O que é o ESP32-S3 especificamente?
O ESP32-S3 é um MCU fabricado pela empresa **Espressif Systems** (chinesa). Características principais:

| Característica | Valor |
|---------------|-------|
| CPU | Xtensa LX7 dual-core, até 240 MHz |
| RAM | 512 KB SRAM interna |
| Flash | Geralmente 4–16 MB (externo) |
| Wi-Fi | 802.11 b/g/n (2.4 GHz) integrado |
| Bluetooth | BLE 5.0 integrado |
| GPIO | 45 pinos |
| ADC | 20 canais de 12 bits |
| USB | USB OTG nativo |
| Preço | ~R$ 45 no DevKit |

> **O "S3" faz diferença?** Sim. O ESP32-S3 tem **aceleração vetorial de AI** integrada (instruções SIMD/DSP), o que permite pré-processar sinais dos sensores com filtros digitais diretamente no chip, sem precisar enviar dados brutos. Isso reduz o volume de transmissão em ~40% e melhora a precisão das leituras.

### O que o ESP32-S3 faz no Yara Box?
- Lê os **6 sensores** via ADC (analógico) e GPIO (digital/interrupção)
- Aplica **filtros digitais e calibração** nas leituras
- Executa a **lógica de barreiras** e decide se a água está segura
- Envia **telemetria MQTT** para a nuvem via modem LTE-M
- Recebe **atualizações de firmware OTA**
- Gerencia o **watchdog** e a comunicação com o STM32

### Por que não apenas Arduino?
Arduino (ATmega328) tem CPU de 8 bits a 16 MHz, sem Wi-Fi, sem processamento de sinal. É ótimo para projetos simples. Para IoT industrial com telemetria e OTA, o ESP32-S3 é vastamente superior.

---

## 4. O STM32 — POR QUE NÃO SÓ MAIS UM ESP?

### "Por que dois MCUs? Um ESP32 com RTOS não basta?"
Esta é **a pergunta mais importante da defesa**. A resposta exige entender a diferença entre falha de software e isolamento físico de falha.

### O problema de usar apenas um MCU
Se o ESP32-S3 for o único MCU e tiver:
- Um **bug de firmware** (loop infinito, ponteiro nulo, stack overflow)
- Uma **corrupção de memória** (bit flip causado por radiação cósmica ou ruído elétrico)
- Uma **exceção não tratada** no código de telemetria

O sistema inteiro para. A válvula pode ficar **presa aberta** (deixando água possivelmente contaminada passar) ou simplesmente não responder.

Um RTOS (Sistema Operacional de Tempo Real) resolve **prioridade de tarefas** (garante que a leitura do sensor tem prioridade maior que o envio de dados), mas **não resolve isolamento físico de falha**. Se o chip travar, todos os processos do RTOS param juntos.

### A solução: STM32L432 como MCU de Segurança
O **STM32L432** é fabricado pela **STMicroelectronics** (empresa europeia, com fábricas na França e Itália). Características relevantes:

| Característica | Valor |
|---------------|-------|
| CPU | ARM Cortex-M4, 80 MHz |
| RAM | 64 KB SRAM |
| Flash | 256 KB |
| Consumo | Extremamente baixo (categoria L = Low Power) |
| Certificação | AEC-Q100 (automotivo/industrial) |
| Preço | ~R$ 18 |

### O que o STM32 faz no Yara Box?
**Uma única responsabilidade:** controlar a válvula com base na assinatura recebida do ESP32.

```
Recebeu mensagem UART com CRC-16 válido e assinatura correta
  → Executa comando (abre ou fecha válvula)

Não recebeu mensagem em X segundos
  → Fecha válvula automaticamente (watchdog)

Recebeu mensagem corrompida (CRC inválido)
  → Ignora + fecha válvula
```

### Por que STM32 e não um segundo ESP32?
Três razões:

1. **Firmware mínimo, imutável**: O STM32 tem apenas ~2 KB de código. Menos código = menos bugs possíveis. O firmware do STM32 **nunca é atualizado remotamente (OTA)**. Isso significa que um bug num update do ESP32 não pode comprometer a válvula.

2. **Isolamento físico real**: São dois chips diferentes, dois cristais de clock diferentes, duas fontes de alimentação independentes. Uma falha de hardware no ESP32 não afeta o STM32.

3. **Certificação industrial**: O STM32L432 tem certificações de qualidade industrial e automotiva. É mais robusto para ambientes com variação de temperatura, vibração e ruído elétrico.

### A analogia perfeita
Aviões comerciais têm **computadores de voo redundantes e fisicamente separados** (não é apenas software redundante no mesmo chip). Se o computador principal falhar, o secundário assume. Se o secundário também falhar, os sistemas mecânicos de emergência entram. Cada camada é fisicamente independente.

O Yara Box faz o mesmo: ESP32 é o "computador de voo principal" e STM32 é o "sistema de segurança físico independente".

---

## 5. COMO OS DOIS MCUs CONVERSAM ENTRE SI

### O protocolo UART com CRC-16
**UART** (Universal Asynchronous Receiver-Transmitter) é a forma mais simples de comunicação serial entre dois chips. Funciona com dois fios: TX (transmissão) e RX (recepção).

```
ESP32-S3 TX ──────────────→ STM32L432 RX
ESP32-S3 RX ←────────────── STM32L432 TX
```

Cada mensagem que o ESP32 envia para o STM32 tem o formato:
```
[HEADER 2 bytes] [COMANDO 1 byte] [DADOS 4 bytes] [CRC-16 2 bytes]
```

### O que é CRC-16?
**CRC** = Cyclic Redundancy Check. É um algoritmo matemático que gera um "número de verificação" de 16 bits a partir do conteúdo de uma mensagem.

Funciona assim:
1. O ESP32 calcula o CRC-16 da mensagem antes de enviar
2. Inclui o CRC no final da mensagem
3. O STM32 recebe a mensagem e **recalcula o CRC**
4. Se o CRC calculado bater com o CRC recebido → mensagem íntegra
5. Se não bater → mensagem corrompida (ruído elétrico, interferência) → descarta + fecha válvula

Isso garante que mesmo ruído elétrico do campo (motor de bomba, raio, etc.) não possa corromper um comando de "abre válvula" sem ser detectado.

---

## 6. OS 7 SENSORES — POR QUE CADA UM FOI ESCOLHIDO

### Sensor 1 — Turbidez (DFRobot SEN0189)
**O que mede:** Partículas em suspensão na água (argila, areia, matéria orgânica). Medido em **NTU** (Nephelometric Turbidity Units).

**Como funciona fisicamente:** Um LED infravermelho ilumina a água. Um fotodetector mede a luz **dispersada** pelas partículas em ângulo de 90°. Quanto mais partículas, mais luz é dispersada, maior o sinal elétrico. O ESP32 lê esse sinal pelo ADC e converte para NTU via curva de calibração.

**Limite adotado:** < 400 NTU (CONAMA 357, classe 3 — água para dessedentação de animais).

**Por que esse sensor:** O SEN0189 é analógico (saída 0–5V convertida pelo ADC), tem boa linearidade na faixa 0–1000 NTU e custo acessível (~R$ 175).

**Conexão:** GPIO 36 (ADC canal 0 do ESP32-S3)

---

### Sensor 2 — pH (DFRobot SEN0169)
**O que mede:** Potencial hidrogeniônico — a concentração de íons H⁺ na água. Escala de 0 (muito ácido) a 14 (muito alcalino). Água neutra = pH 7.

**Como funciona fisicamente:** O eletrodo de pH contém um vidro especial permeável a íons H⁺. A diferença de concentração de H⁺ entre o interior do eletrodo e a água externa gera uma **tensão elétrica** (efeito Nernst). Essa tensão é ~59 mV por unidade de pH a 25°C.

**Limite adotado:** pH 6,5 a 8,5 (faixa ideal para bovinos — CONAMA 357 + literatura pecuária).

**Por que esse sensor:** O SEN0169 inclui o eletrodo de vidro + condicionador de sinal. Saída analógica. Custo ~R$ 100. Atenção: eletrodo de pH requer calibração com tampões de referência (pH 4,0 e pH 7,0) a cada 3–6 meses.

**Conexão:** GPIO 39 (ADC)

---

### Sensor 3 — TDS/Condutividade (EC-018)
**O que mede:** TDS = Total Dissolved Solids (Sólidos Totais Dissolvidos), em mg/L ou ppm. Indica a quantidade de sais minerais, metais e outras substâncias dissolvidas.

**Como funciona fisicamente:** Aplica uma **corrente elétrica alternada** entre dois eletrodos mergulhados na água. A condutividade elétrica da água é proporcional à concentração de íons dissolvidos. Mais sais dissolvidos → mais íons → maior condutividade → maior corrente medida. O sensor converte a condutividade (μS/cm) em TDS via fator de conversão calibrado.

**Por que TDS e não condutividade direta?** TDS é o parâmetro regulamentado para uso em pecuária. A Fazenda 6 (poço salobro) tem TDS de 1.850 mg/L naturalmente — o limiar dela será configurado em ~3.000 mg/L em vez dos 1.000 mg/L padrão.

**Limite padrão:** < 1.000 mg/L (ajustado por fazenda via nuvem).

**Conexão:** GPIO 34 (ADC)

---

### Sensor 4 — ORP / Cloro (Atlas OR-2)
**O que mede:** ORP = Oxidation-Reduction Potential (Potencial de Oxidação-Redução), em milivolts. Mede a capacidade geral da água de **oxidar ou reduzir substâncias** — que é exatamente o mecanismo pelo qual desinfetantes (cloro, ozônio) eliminam bactérias.

**Como funciona fisicamente:** Eletrodo de platina e eletrodo de referência (calomelano ou Ag/AgCl). A diferença de potencial eletroquímico entre eles corresponde ao ORP da água.

**Por que ORP e não eletrodo de cloro residual direto?**
Esta é uma das perguntas mais comuns. Três razões:
1. **Robustez:** Eletrodos de cloro residual têm membrana sensível que degrada rapidamente em campo rural (temperatura, poeira, UV). Vida útil de 3–6 meses vs. 1–2 anos do eletrodo ORP.
2. **Generalidade:** ORP mede a eficácia de desinfecção seja qual for o agente (cloro, hipoclorito, ozônio, UV). Se a Wara mudar o processo de desinfecção, o sensor ORP continua válido.
3. **Correlação científica:** Acima de 300 mV de ORP, a literatura mostra que a ação desinfetante do cloro é eficaz para inativação de E. coli. É o parâmetro que o setor de saneamento usa mundialmente.

**Limite adotado:** > 300 mV.

**Conexão:** GPIO 32 via INA219 (amplificador de instrumentação para o sinal diferencial do eletrodo)

---

### Sensor 5 — Vazão (YF-S201)
**O que mede:** Fluxo de água em litros por minuto, passando pelo sistema de filtração.

**Como funciona fisicamente:** Uma hélice plástica gira dentro de um tubo com a passagem de água. Um **sensor Hall** conta as voltas magnéticas da hélice. Cada volta corresponde a um volume calibrado de água. O ESP32 conta os **pulsos por segundo** via interrupção de GPIO e converte para L/min.

**Por que medir vazão?** Serve como indicador de que o **filtro não está obstruído**. Se a vazão cair abaixo de 0,5 L/min com a bomba ligada, o filtro está saturado e precisa ser trocado. É também um indicador de falha mecânica da bomba.

**Diferença para o sensor ∆P:** Ambos indicam estado do filtro, mas por ângulos diferentes. Vazão mede o efeito (menos água passa), ∆P mede a causa (mais resistência hidráulica). Ter os dois aumenta a confiabilidade do diagnóstico.

**Limite adotado:** > 0,5 L/min.

**Conexão:** GPIO 19 (interrupção de borda de subida — conta cada pulso da hélice)

---

### Sensor 6 — ∆P Filtro (MSLPC01)
**O que mede:** Pressão diferencial entre a entrada e a saída do elemento filtrante, em kPa.

**Como funciona fisicamente:** Um sensor de pressão diferencial tem dois pontos de medição: upstream (antes do filtro) e downstream (depois do filtro). A diferença de pressão entre os dois pontos é proporcional à **resistência hidráulica** do filtro. Um filtro limpo tem ∆P baixo. Conforme acumula partículas, a resistência aumenta e o ∆P sobe.

**Por que isso é valioso para manutenção preditiva?** O ∆P cresce de forma previsível ao longo do tempo. Se o sistema mede que o ∆P cresce ~5 kPa por semana, pode calcular: "em X dias o filtro estará saturado" e agendar a troca **antes** da falha.

**Limite adotado:** < 50 kPa (acima disso, filtro saturado → fecha válvula).

**Conexão:** GPIO 35 (ADC)

---

### Sensor 7 — Nível do Bebedouro (JSN-SR04T — Opcional)
**O que mede:** Distância até a superfície da água no bebedouro, por ultrassom.

**Como funciona fisicamente:** Emite um pulso ultrassônico e mede o tempo até o eco retornar. Tempo × velocidade do som = distância. Converte distância em nível de água.

**Por que opcional?** Não é uma barreira de qualidade de água, mas um indicador operacional (vazamento, obstrução na pipa de distribuição, bebedouro vazio). Pode ser instalado em bebedouros-piloto por fazenda (não necessariamente em todos os 1.470), dado o custo ~R$ 60/unidade.

---

## 7. CONECTIVIDADE — DO ZERO AO MQTT

### Por que não Wi-Fi?
Wi-Fi precisa de **infraestrutura local**: roteador, cabo de energia para o roteador, cobertura de alguns metros. Uma fazenda com 400 bebedouros espalhados por centenas de hectares não tem como cobrir tudo com Wi-Fi. É economicamente e logisticamente inviável.

### A solução: Conectividade Celular IoT
O Yara Box usa tecnologias celulares **desenvolvidas especificamente para IoT** (dispositivos que enviam poucos dados, raramente, com baixo consumo de energia):

#### LTE-M (Cat-M1) — Primeira escolha
- **O que é:** Uma faixa do espectro celular 4G dedicada a dispositivos IoT. "M" de "Machine Type Communication".
- **Por que usar:** Baixo consumo de energia, suporta mobilidade (importante para dispositivos que podem ser movidos), boa velocidade para OTA (~1 Mbps), cobertura em expansão no Brasil (Vivo, Claro, Tim têm LTE-M).
- **Consumo:** ~6 mA em transmissão vs. ~200 mA de um 4G normal.

#### NB-IoT (Narrowband IoT) — Fallback 1
- **O que é:** Outra faixa celular IoT, ainda mais eficiente em energia, usa banda muito estreita (180 kHz).
- **Por que usar:** Penetra melhor em áreas rurais remotas, funcionamenot em sinal fraquíssimo (-114 dBm vs. -90 dBm do LTE normal).
- **Limitação:** Não suporta mobilidade nem velocidades altas. Suficiente para telemetria de 200–300 bytes.

#### 2G (GPRS) — Fallback 2
- **O que é:** Tecnologia celular legacy (dos anos 90), ainda ativa no Brasil.
- **Por que usar:** Tem cobertura em praticamente **todo o território nacional**, inclusive áreas onde LTE-M e NB-IoT não chegam.
- **Limitação:** Consome mais energia, latência maior. Mas é o último recurso garantido.

### O Módulo Quectel BG95-GL
Este é o **modem celular** integrado ao Yara Box. Por que este específico?
- Suporta **LTE-M + NB-IoT + 2G em um único chip**
- Tem **eSIM integrado** (SIM virtual/programável)
- Seleciona automaticamente a melhor operadora disponível no local
- Custo: ~R$ 180

**O que é eSIM?** Um SIM card tradicional é um chip físico que só funciona com uma operadora (a que você contratou). O eSIM é **programável por software**: você pode "instalar" um perfil de operadora sem trocar o chip físico. Isso permite que o BG95-GL troque entre Vivo, Claro, Tim e outras automaticamente, sem intervenção humana.

### O Protocolo MQTT

**MQTT** = Message Queuing Telemetry Transport. É um protocolo de comunicação criado nos anos 90 pela IBM para telemetria de oleodutos em locais remotos. Hoje é o padrão da indústria para IoT.

#### O modelo pub/sub (publish/subscribe)
MQTT não funciona como HTTP (você pede algo e recebe). Funciona com **publicadores e subscritores**:

```
[Yara Box]  ──publica telemetria──→  [Broker MQTT]  ──distribui──→  [Servidor de Nuvem]
[Servidor]  ──publica comando──────→  [Broker MQTT]  ──entrega──→   [Yara Box]
```

O **Broker** é um servidor intermediário (ex: AWS IoT Core, HiveMQ). Ele recebe mensagens de quem publica e distribui para quem está subscrito ao mesmo "tópico".

Um tópico é como um endereço. Exemplo:
```
wara/fazenda1/unidade007/telemetria  ← Yara Box publica dados
wara/fazenda1/unidade007/comando     ← Servidor publica comandos
```

#### Por que MQTT é melhor que HTTP para IoT?
| Característica | HTTP | MQTT |
|---------------|------|------|
| Header por mensagem | 200–800 bytes | 2 bytes |
| Modelo | Request/Response | Pub/Sub |
| Conexão | Nova a cada requisição | Persistente |
| Funciona offline? | Não (perde requisição) | Sim (QoS 1: reentrega) |
| Custo computacional | Alto (TLS por requisição) | Baixo (TLS uma vez) |

#### O que é QoS no MQTT?
QoS = Quality of Service. Define a garantia de entrega:
- **QoS 0:** Fire and forget — envia e esquece. Pode perder.
- **QoS 1:** At least once — garante que chega pelo menos 1 vez (pode duplicar, mas o sistema trata).
- **QoS 2:** Exactly once — entrega garantida e sem duplicatas (mais pesado).

O Yara Box usa QoS 1: garantia de entrega sem complexidade excessiva.

#### O que é TLS 1.3?
**TLS** = Transport Layer Security. É o mesmo protocolo que o "HTTPS" do browser usa. Garante:
- **Criptografia:** Ninguém pode ler os dados em trânsito (eavesdropping)
- **Autenticação:** O broker sabe que é o Yara Box legítimo (não um dispositivo falso)
- **Integridade:** Ninguém pode modificar os dados em trânsito

Cada Yara Box tem um **certificado digital único** gravado na flash durante fabricação. É como um "RG" eletrônico do dispositivo.

### A Fila Local Persistente
O que acontece quando não há sinal algum?

O ESP32-S3 tem memória flash interna. Quando não há conectividade, as leituras de sensores são armazenadas localmente com **timestamp real** (hora obtida via NTP na última sincronização).

Quando a conexão volta:
1. O ESP32 detecta reconexão (o BG95-GL reporta sinal)
2. Abre conexão MQTT com o broker
3. Publica as mensagens da fila **em ordem cronológica**
4. O servidor recebe e indexa com os timestamps originais

Resultado: mesmo que o dispositivo fique 3 dias sem sinal, o histórico completo chega íntegro ao servidor quando a conexão voltar.

### Cálculo de Consumo de Dados
- Cada mensagem de telemetria: ~200–300 bytes (JSON comprimido)
- Frequência: 1 por 15 minutos = 4/hora = 96/dia
- Por unidade: 96 × 300 bytes = ~28 KB/dia = ~0,84 MB/mês
- Para 120 unidades: ~100 MB/mês

Na prática com compressão e payloads menores: ~60 MB/mês para a frota inteira. Compatível com qualquer plano IoT básico (~R$ 10–20/mês por SIM).

---

## 8. COMO 120 UNIDADES OPERAM REMOTAMENTE

### O Heartbeat
Cada Yara Box envia um **heartbeat** (sinal de vida) a cada **15 minutos** para o servidor. Este heartbeat inclui:
- Timestamp atual
- Status dos 6 sensores (valores e flags de erro)
- Nível de bateria (SOC — State of Charge)
- Estado atual da máquina de estados (OPERATING, ALERT, LOCKED)
- Versão do firmware ativo
- Número de mensagens na fila local (para saber se há backlog)

### Diagnóstico de Falha Remoto

Quando uma unidade para de responder, o servidor tem 3 hipóteses:

```
Unidade para de enviar heartbeat
         ↓
Verifica log histórico local (sincronizado no último heartbeat)
         ↓
┌─────────────────────────────────────────────────────┐
│ Log tem entradas recentes mas sem envio?            │
│   → SEM SINAL: dispositivo funcionando, sem rede   │
│   → Ação: aguardar reconexão; dados chegam na fila │
├─────────────────────────────────────────────────────┤
│ Log vazio a partir de certo momento?                │
│   → SEM ENERGIA: dispositivo sem power             │
│   → Ação: alerta urgente para inspeção física      │
├─────────────────────────────────────────────────────┤
│ Heartbeat chegando mas com flag de erro crítico?    │
│   → SAFE MODE: dispositivo em estado de erro        │
│   → Ação: diagnóstico remoto, código de erro       │
└─────────────────────────────────────────────────────┘
```

**Por que isso é poderoso?** A equipe de campo não precisa visitar cada unidade para saber o problema. O sistema já diz: "Unidade 047 da Fazenda 3: sem energia desde 14h23 de terça — mande um técnico com testímetro e carregador de bateria de reserva."

### Manutenção Preditiva
O sistema não monitora apenas valores pontuais — monitora **tendências** ao longo do tempo.

#### Exemplo 1 — Filtro
O sensor ∆P registra:
- Semana 1: 10 kPa
- Semana 2: 15 kPa
- Semana 3: 20 kPa
- Semana 4: 25 kPa (crescimento linear de ~5 kPa/semana)

O servidor extrapola: **"Filtro da Unidade 012 chegará ao limite de 50 kPa em 5 semanas. Agendar troca do elemento filtrante."**

A troca é feita antes da falha. O sistema nunca fecha a válvula por filtro saturado — porque a troca foi feita preventivamente.

#### Exemplo 2 — Bateria
A bateria LiFePO4 tem um parâmetro chamado **SOH** (State of Health — Estado de Saúde). Representa a capacidade atual como percentual da capacidade original:
- Nova: SOH = 100%
- Após 1.000 ciclos: SOH ~85%
- Após 2.000 ciclos: SOH ~70% (limite de substituição recomendado)

O INA226 monitora corrente e tensão da bateria. O servidor calcula o SOH por ciclo e avisa quando a substituição se aproxima.

#### Exemplo 3 — Horas de Bomba
A bomba d'água tem vida útil em horas de operação. O sistema conta as horas e avisa preventivamente a manutenção dos rolamentos.

### Painel de Gestão da Frota
O servidor apresenta um dashboard com:
- Grid de 120 unidades, coloridas por status:
  - Verde: OPERATING (tudo OK)
  - Amarelo: ALERT (parâmetro fora da faixa, válvula fechada)
  - Vermelho: LOCKED (bloqueado, aguarda reset manual)
  - Cinza: Sem comunicação (sem sinal/energia)
- Gráficos de tendência por unidade
- Fila de manutenção preditiva ordenada por urgência
- Log de eventos com timestamps

---

## 9. OTA — ATUALIZAR FIRMWARE SEM TOCAR O DISPOSITIVO

### O que é OTA?
**OTA** = Over-The-Air Update. É o processo de atualizar o software (firmware) de um dispositivo remoto via rede, sem precisar de acesso físico.

É o mesmo conceito de "atualizar seu celular pelo Wi-Fi" — mas para dispositivos embarcados em campo.

### Por que OTA é arriscado em 120 dispositivos?
Se a nova versão de firmware tiver um bug, pode deixar **toda a frota inoperante** simultaneamente. Imagine: todas as 120 Yara Boxes param de funcionar às 3h da manhã num domingo — 70.000 bovinos sem acesso a água tratada.

### Solução 1 — Particionamento A/B
O ESP32-S3 tem memória flash suficiente para armazenar **duas cópias** do firmware:

```
┌─────────────────┬─────────────────┐
│  Partição A     │  Partição B     │
│  (ativa v1.2)   │  (nova v1.3)   │
│                 │                 │
│  Sistema        │  Download OTA   │
│  em execução    │  ocorre aqui    │
└─────────────────┴─────────────────┘
```

**Processo de atualização:**
1. Download da nova versão ocorre na partição **inativa** (B) — sem interromper operação
2. Download concluído → verifica hash/assinatura criptográfica
3. Reinicia o ESP32, que agora executa a partição B
4. Período de teste: **5 minutos** com monitoramento de heartbeat
5. Se tudo OK → confirma B como ativa permanentemente
6. Se qualquer falha → **reverte automaticamente** para A, sem intervenção humana

### Solução 2 — Rollout Canário
Mesmo com partição A/B, bugs sutis só aparecem com dados reais de campo. A estratégia canário garante que o problema seja detectado em **1 unidade** antes de afetar as 120:

**Fase 1:** Nova versão enviada para **1 unidade por fazenda** (6 unidades total — as mais estáveis historicamente)

**Fase 2:** Monitoramento por **72 horas** de:
- Heartbeat sem lacunas a cada 15 minutos
- Distribuição estatística das leituras de sensores (dentro do padrão histórico)
- Consumo de energia dentro do baseline
- Nenhuma válvula travada ou estado de LOCKED inexplicado

**Fase 3:** Se 72h sem anomalias → deploy para **todas as 114 unidades restantes**

**Fase 4 (se anomalia):** Rollback automático das unidades canário, deploy cancelado globalmente, alerta para equipe de desenvolvimento

### Por que o STM32 nunca recebe OTA?
O STM32 tem firmware mínimo com **uma única função**: ler o estado do ESP32 e controlar a válvula. Não há funcionalidade a ser adicionada. Qualquer atualização seria risco sem benefício. O firmware do STM32 é gravado **uma única vez** na fábrica e nunca modificado em campo.

---

## 10. ENERGIA — LiFePO4 E DC BUS

### O problema de energia no campo
Fazendas têm:
- Rede elétrica instável (quedas frequentes)
- Painéis solares que não geram à noite ou em dias nublados
- Temperatura ambiente variando de -5°C a +45°C no Brasil

### A arquitetura DC Bus
A solução é um **barramento DC** onde a bateria é o **único elemento que alimenta a carga**:

```
Painel Solar 30W → Controlador MPPT → ─────┐
                                            │
Rede AC → Retificador Meanwell → ──────────┤→ Bateria LiFePO4 48V 100Ah → Carga (Yara Box)
                                            │
                                      ──────┘
```

**Vantagem crítica:** A transição entre fontes é **imperceptível**. O circuito da carga nunca vê a troca de fonte — sempre vê a bateria. Não há glitch de tensão, não há reset do MCU, não há interrupção de operação.

Compare com a alternativa ruim:
```
Solar → Carga (com bateria apenas como backup)
```
Nessa alternativa, quando o sol some, há uma transição brusca que pode resetar o ESP32 e causar perda de dados.

### O que é MPPT?
**MPPT** = Maximum Power Point Tracking (Rastreamento do Ponto de Máxima Potência).

Um painel solar tem uma curva I-V (corrente × tensão). O ponto de máxima potência (MPP) muda conforme a iluminação e temperatura. O controlador MPPT **ajusta continuamente** a impedância de carga para sempre extrair o máximo de energia possível do painel.

Sem MPPT, você extrai em média 70–80% da potência disponível. Com MPPT, você extrai 97–99%. Em um sistema alimentado a solar, isso representa semanas de autonomia adicional ao ano.

O **EPEVER** é um fabricante de controladores MPPT confiáveis e de baixo custo para aplicações rurais.

### Por que LiFePO4?
**LiFePO4** = Lithium Iron Phosphate (Fosfato de Ferro-Lítio). Uma das várias químicas de bateria de lítio disponíveis:

| Química | Segurança | Ciclos | Temp | Custo |
|---------|-----------|--------|------|-------|
| LiFePO4 | Excelente | 2.000–3.000 | -20°C a +60°C | Médio |
| LiCoO2 (Li-íon celular) | Moderada | 300–500 | 0°C a +45°C | Baixo |
| NMC (carros elétricos) | Boa | 500–1.000 | -20°C a +50°C | Alto |
| Lead-acid (chumbo) | Boa | 300–500 | -10°C a +40°C | Muito baixo |

**LiFePO4 foi escolhida por:**
1. **Segurança:** Sem risco de combustão térmica (thermal runaway). Essencial em campo rural onde não há equipe treinada para incêndio.
2. **Ciclos:** 2.000–3.000 ciclos ≈ 6–8 anos de vida útil (com ciclo diário de solar)
3. **Temperatura:** Opera de -20°C a +60°C sem degradação significativa
4. **Tensão estável:** Curva de descarga flat (tensão estável durante 80% da descarga)

### O INA226 — Monitor de Energia
O **INA226** é um chip de monitoramento de corrente e tensão com comunicação I2C. No Yara Box, há **3 unidades INA226**, uma em cada ponto de medição:
- INA226 #1: Saída do painel solar
- INA226 #2: Saída da rede AC
- INA226 #3: Barramento DC (entrada da carga)

O ESP32 lê os valores via I2C a cada minuto e publica no heartbeat. Isso permite rastrear:
- Quanto de energia o solar gerou hoje
- Quanto a rede contribuiu
- Qual é o estado de carga (SOC) da bateria
- Se a bateria está carregando ou descarregando e com qual corrente

**Por que 3 INA226 em vez de um?** Cada ponto de medição tem tensão e corrente diferentes. Medir os três independentemente permite detectar falhas específicas: "Painel solar não está gerando — verifique se está sujo ou com fiação danificada."

---

## 11. FIRMWARE — A MÁQUINA DE ESTADOS

### O que é uma máquina de estados?
Uma máquina de estados (FSM — Finite State Machine) é uma forma de organizar o comportamento de um sistema. O sistema está sempre em **um estado** de um conjunto finito, e **transições** entre estados ocorrem mediante eventos ou condições.

É a forma mais robusta de escrever firmware de controle, porque em qualquer instante você sabe exatamente em que estado o sistema está e o que ele deve fazer.

### Os 4 Estados do Yara Box

#### Estado: INITIALIZING (Inicializando)
- **Entrada:** Boot do sistema (ligou ou resetou)
- **O que faz:**
  1. Autoteste de todos os 6 sensores (leitura e verificação de range)
  2. Conecta ao modem LTE-M
  3. Sincroniza hora via NTP (Network Time Protocol — protocolo que ajusta o relógio interno com servidores de tempo na internet)
  4. Autentica com o broker MQTT
  5. Verifica integridade do firmware (hash)
- **Saída:** → OPERATING (se tudo OK) | → ALERT (se falha detectada no autoteste)

#### Estado: OPERATING (Operando)
- **Entrada:** Autoteste bem-sucedido
- **O que faz:**
  1. Lê todos os 6 sensores a cada **60 segundos**
  2. Aplica lógica de barreiras (AND lógico)
  3. Mantém válvula aberta enquanto `agua_segura == true`
  4. Publica heartbeat + telemetria a cada **15 minutos**
  5. Verifica fila de comandos OTA e configuração remota
- **Saída:** → ALERT (se qualquer barreira falhar)

#### Estado: ALERT (Alerta)
- **Entrada:** Qualquer barreira fora do limiar
- **O que faz:**
  1. **Fecha a válvula imediatamente** (via STM32)
  2. Aumenta frequência de leitura de sensores para **10 segundos**
  3. Publica alerta imediato no tópico MQTT de alertas
  4. Inicia contador de 30 minutos
- **Saída:** → OPERATING (se todos os parâmetros voltarem ao normal) | → LOCKED (se alerta persistir > 30 minutos)

#### Estado: LOCKED (Bloqueado)
- **Entrada:** Alerta persistente por mais de 30 minutos
- **O que faz:**
  1. Válvula permanece fechada e **bloqueada** (ignora comandos de abertura)
  2. Envia notificação crítica para o gestor
  3. Registra evento no log imutável
  4. Aguarda **reset manual autorizado** (enviado pelo operador via nuvem com autenticação)
- **Saída:** → INITIALIZING (após reset autorizado)

### Por que o estado LOCKED?
Imagine que a água tem E. coli confirmada por uma amostragem manual. Sem o estado LOCKED, um operador poderia erroneamente enviar um reset remoto e a água contaminada voltaria a circular. O LOCKED exige que um operador **deliberadamente** autorize o desbloqueio — não pode ser acidental.

---

## 12. BOM — BILL OF MATERIALS JUSTIFICADO

| # | Componente | Referência | Módulo | Custo | Justificativa |
|---|-----------|-----------|--------|-------|---------------|
| 1 | ESP32-S3 | ESP32-S3-DevKitC | Processamento | R$ 45 | MCU principal com Wi-Fi, aceleração vetorial para DSP, 45 GPIOs |
| 2 | STM32L432 | STM32L432KCU6 | Segurança | R$ 18 | MCU de segurança, ARM Cortex-M4, firmware imutável |
| 3 | Modem Quectel | BG95-GL | Conectividade | R$ 180 | LTE-M + NB-IoT + 2G em um chip, eSIM integrado |
| 4 | Sensor Turbidez | DFRobot SEN0189 | Sensoriamento | R$ 175 | Analógico, faixa 0–1000 NTU, boa linearidade |
| 5 | Sensor pH | DFRobot SEN0169 | Sensoriamento | R$ 100 | Eletrodo de vidro + condicionador de sinal integrado |
| 6 | Sensor TDS | EC-018 | Sensoriamento | R$ 90 | Condutividade → TDS, eletrodos de grafite de longa vida |
| 7 | Sensor ORP | Atlas OR-2 | Sensoriamento | R$ 300 | Eletrodo de platina, mais robusto que cloro residual direto |
| 8 | Sensor Vazão | YF-S201 | Sensoriamento | R$ 125 | Sensor Hall, 1–30 L/min, conexão rosca padrão |
| 9 | Sensor ∆P | MSLPC01 | Sensoriamento | R$ 120 | Diferencial 0–100 kPa, saída 0–5V, IP65 |
| 10 | Drivers + Relés + MOSFET | — | Acionamento | R$ 150 | Relés 24V para válvula, MOSFETs para bomba |
| 11 | Monitor de Energia | INA226 × 3 | Energia | R$ 75 | I2C, 0–36V, ±3.2A, precisão ±0,1% |
| 12 | Bateria LiFePO4 | 48V 100Ah | Energia | R$ 1.500 | Maior item do BOM — garante 5–7 dias de autonomia |
| 13 | Controlador MPPT | EPEVER | Energia | R$ 350 | Eficiência 99%, protege contra sobrecarga e descarga profunda |
| 14 | Retificador Rede AC | Meanwell | Energia | R$ 200 | Retificador industrial 110/220V → 48V, IP67 |
| 15 | Conectores M12 + Cabos | IP68 | Mecânico | R$ 100 | IP68 garante vedação em submersão — essencial em ambiente molhado |
| 16 | Caixa IP67 | Policarbonato | Mecânico | R$ 250 | Resistência a poeira, chuva, sol e impacto |
| **TOTAL** | | | | **R$ 3.998** | Dentro da meta de eletrônica para o produto de R$ 10–11 mil |

**Contexto do custo:** O produto Yara completo (incluindo mecânica, hidráulica, instalação) tem custo-alvo de R$ 10.000–11.000. A eletrônica a R$ 3.998 representa ~40% desse total, que é uma proporção razoável para IoT industrial.

**ROI (Retorno do Investimento):** Um bovino perdido por doença relacionada à água vale R$ 3.000–5.000. Em 70.000 cabeças, 0,1% de mortalidade evitável = 70 animais = R$ 210.000–350.000 de prejuízo por ciclo. O Yara Box se paga na prevenção de menos de 2 perdas/ano por unidade.

**Custo em escala:** Com 500 unidades, o custo unitário cai para ~R$ 2.800 (economias de escala em bateria, modem e PCB).

---

## 13. REFERÊNCIAS CIENTÍFICAS

### Por que mencionar artigos?

A pergunta não dita da banca é: **"Você inventou esse modelo ou ele é baseado em evidência científica?"**. Responder com referências estabelece credibilidade.

---

### Artigo 1 — Artigo Principal do Projeto

**Sharpe, T., Iribagiza, C., Iorkumbur, E. et al.** (2022). *"Electronic sensors to monitor functionality and usage trends of rural water infrastructure in Plateau State, Nigeria."* Development Engineering, 7, 100100. Elsevier.

**O que este artigo mostra:**
- Estudo com **397 bombas d'água** monitoradas remotamente na Nigéria por 12 meses (2021)
- 200 pontos instrumentados com sensores IoT conectados via satélite
- Resultado: sistema atingiu **91,7% de acurácia** no diagnóstico automático de funcionalidade das bombas (96,1% para bombas manuais, 93,2% para poços elétricos)
- **Confirmação chave:** O monitoramento remoto por sensores é estatisticamente representativo da realidade de campo — você não precisa ir fisicamente a cada ponto para saber o que está acontecendo.

**Como usar na sua defesa:**
> *"A escolha de usar sensores remotos em vez de inspeções físicas tem respaldo científico. Sharpe et al. (2022) monitoraram 397 poços rurais na Nigéria com sensores IoT e obtiveram 91,7% de acurácia no diagnóstico automático de falhas — validando exatamente a abordagem de gestão remota de frota que o Yara Box implementa."*

**Limitação honesta do artigo** (mostra que você leu de verdade): O sistema teve dificuldade em distinguir "bomba quebrada" de "bomba sem uso". No Yara Box isso não é problema porque o sensor de vazão mede fluxo real — é fisicamente impossível confundir "não usado" com "quebrado".

---

### Artigo 2 — Base Metodológica

**WHO (World Health Organization)** (2004). *"Water Safety Plans: Managing drinking-water quality from catchment to consumer."* WHO Press, Geneva.

**O que este documento estabelece:**
- O conceito de **Planos de Segurança da Água** — identificar e controlar riscos em cada etapa do processo de tratamento
- A metodologia de **barreiras múltiplas** (Multiple Barrier Approach): quanto mais barreiras independentes validadas, menor a probabilidade de contaminação na saída
- Fundamento: é impossível medir todos os patógenos em tempo real, então valida-se o processo

**Como usar na sua defesa:**
> *"A premissa central do Yara Box não foi inventada por mim — é a metodologia dos Planos de Segurança da Água da OMS de 2004. Organizações que distribuem água segura em escala — da ONU a empresas de saneamento de países desenvolvidos — usam exatamente esse modelo: validar o processo, não tentar medir o patógeno."*

---

### Artigo 3 — Analogia com HACCP

**Codex Alimentarius Commission** (2020). *"General Principles of Food Hygiene — Hazard Analysis and Critical Control Points (HACCP) System."* FAO/WHO.

**Como usar:**
> *"A lógica AND do Yara Box — onde todas as barreiras precisam estar OK simultaneamente — é análoga ao HACCP da indústria alimentícia. Em vez de testar cada hambúrguer por salmonela, você valida temperatura de cozimento, higiene e cadeia fria. O mesmo raciocínio, aplicado a água para bovinos."*

---

### Normas Técnicas Relevantes
- **CONAMA Resolução 357/2005:** Define limites de qualidade de água para dessedentação de animais no Brasil (turbidez, pH, TDS, etc.)
- **ABNT NBR 12.217:** Projetos de sistemas de abastecimento de água
- **Embrapa:** Consumo de referência de 50 L/cabeça·dia (até 75 L em dias quentes) para bovinos em terminação

---

## 14. PERGUNTAS QUE PODEM TE FAZER — COM RESPOSTAS

### P1: Por que dois MCUs? Um ESP32 com RTOS não resolve?
**Resposta:** Um RTOS resolve prioridade de tarefas, mas não resolve **isolamento físico de falha**. Se o ESP32 tiver corrupção de memória, exceção não tratada ou bug de firmware, o chip inteiro para — incluindo qualquer RTOS. O STM32 é um **watchdog independente** com firmware mínimo e imutável. Se o ESP32 travar, o STM32 fecha a válvula automaticamente. Isso é isolamento **físico**, não lógico. Analogia: aviões têm computadores de voo **fisicamente** redundantes, não apenas software redundante.

---

### P2: Como garante que um sensor travado em "OK" não causa falso-negativo?
**Resposta:** Duas camadas de proteção:
1. **Lógica AND:** Com 6 barreiras independentes, um sensor travado em "OK" não compromete os outros 5.
2. **Sanity checks:** Se um sensor retorna o mesmo valor exato por 10 leituras consecutivas, ou um valor fisicamente impossível (pH=0, pH=14, turbidez negativa), o firmware classifica como **sensor com falha** e fecha a válvula por precaução. Falha silenciosa detectada → fail-safe ativado.

---

### P3: O custo de R$ 3.998 é justificável?
**Resposta:** Sim. A pergunta certa é "quanto custa *não ter*?". Um bovino perdido por doença relacionada à água vale R$ 3.000–5.000. Em 70.000 cabeças, 0,1% de mortalidade evitável = 70 animais = R$ 210.000–350.000 de prejuízo por ciclo. O Yara Box se paga na prevenção de menos de **2 perdas/ano** por unidade. Além disso, melhora conversão alimentar, reduz antibióticos, e gera dados de rastreabilidade para mercados exportadores (requisito crescente do agronegócio).

---

### P4: Por que LTE-M em vez de Wi-Fi?
**Resposta:** Wi-Fi exige infraestrutura local (roteadores, cabos, energia para o AP). Impossível em fazendas com 400 bebedouros espalhados por centenas de hectares. LTE-M usa a infraestrutura celular **já existente**, foi desenvolvido especificamente para IoT de baixo consumo, e tem cobertura rural vastamente superior. O BG95-GL com eSIM custa ~R$ 180 e elimina toda a infraestrutura de rede local.

---

### P5: Como o rollout canário funciona na prática?
**Resposta:** O backend seleciona 1 unidade por fazenda (6 total — as com histórico mais estável). Envia o novo firmware. Monitora por 72 horas: heartbeat sem lacunas, distribuição estatística de sensores dentro do padrão histórico, consumo de energia dentro do baseline. Se tudo OK → deploy para as 114 restantes. Se qualquer anomalia → rollback automático das unidades canário, alerta para desenvolvimento, deploy cancelado. Um bug que só aparece com dados reais de campo é detectado em 1 unidade antes de afetar toda a frota.

---

### P6: O sistema funciona 100% offline? Por quanto tempo?
**Resposta:** Sim, indefinidamente. A lógica de segurança (leitura de sensores + controle da válvula via STM32) funciona localmente sem necessidade de conectividade. A bateria LiFePO4 garante **5–7 dias** sem recarga nenhuma. Com painel solar em condições razoáveis, a autonomia é indefinida. Os dados são armazenados em flash com timestamp. Quando a conexão retorna, toda a fila sincroniza em ordem cronológica.

---

### P7: Como diferencia "sem sinal" de "sem energia" no painel?
**Resposta:** Comparando o log histórico local (sincronizado no último heartbeat) com o timestamp do último contato:
- **Sem sinal:** Log tem entradas recentes com leituras de sensores, mas sem envio. Dispositivo estava funcionando, sem comunicação. Pode aguardar reconexão.
- **Sem energia:** Log vazio a partir de um certo momento. Dispositivo perdeu power e não gravou nada. Exige inspeção física imediata.
- **Safe mode:** Heartbeat chegando mas com flag de erro — diagnóstico remoto iniciado, código de erro disponível.

Essa diferenciação é crítica para despachar o técnico certo com o equipamento certo.

---

### P8: Por que MQTT e não HTTP ou CoAP?
**Resposta:**
- **Vs HTTP:** MQTT tem header de 2 bytes vs. 200–800 bytes do HTTP. Modelo pub/sub permite que o broker retenha mensagens quando o cliente está offline. Conexão persistente elimina overhead repetido de handshake TLS.
- **Vs CoAP:** CoAP é ótimo para NB-IoT, mas o ecossistema MQTT é mais maduro — AWS IoT, HiveMQ, e todas as plataformas de nuvem IoT têm suporte nativo. Com TLS 1.3, o custo computacional do MQTT no ESP32 é mínimo.

---

### P9: Como funciona a calibração dos sensores em campo remoto?
**Resposta:** Três camadas:
1. **Calibração de fábrica:** Curvas individuais de conversão gravadas na flash de cada unidade.
2. **Detecção automática de deriva:** Se o sensor de pH de uma unidade apresenta deriva sistemática de 0,3 unidades em relação ao padrão histórico, o sistema gera alerta de calibração.
3. **Calibração remota:** O técnico mede localmente com equipamento calibrado e envia os valores de referência via nuvem. O ESP32 ajusta o offset da curva sem acesso físico ao firmware. Intervalo recomendado: 3–6 meses para pH e ORP.

---

### P10: Por que a Fazenda 6 opera com limiar de TDS diferente?
**Resposta:** A Fazenda 6 usa poço profundo salobro — TDS natural de 1.850 mg/L, muito acima do padrão de 1.000 mg/L. Se usasse o limiar padrão, o sistema estaria em alerta permanente (água que o gado sempre bebeu e não causa problema nessa concentração, dentro da tolerância para bovinos). Então o limiar da Fazenda 6 é configurado em ~3.000 mg/L via nuvem. Isso é a **parametrização, não customização**: o hardware é idêntico, os parâmetros mudam por software.

---

### P11: Como funciona a conectividade de 120 unidades em várias fazendas? Precisam de um hub central?
**Resposta:** Não. Cada Yara Box tem seu **próprio modem celular** (BG95-GL) e seu **próprio SIM/eSIM**. Cada unidade é um **nó independente** na rede celular — como 120 celulares diferentes. Todas se conectam diretamente ao mesmo broker MQTT na nuvem (ex: AWS IoT Core) via rede celular, sem precisar de gateway local ou hub de fazenda. Isso simplifica enormemente a instalação (plug and play) e elimina pontos únicos de falha de rede local.

---

### P12: O que acontece se o broker MQTT cair?
**Resposta:** O ESP32 detecta a desconexão via keepalive do MQTT (ping/pong periódico). Os dados continuam sendo gravados na fila local com timestamp. O módulo BG95-GL tenta reconectar automaticamente. Quando o broker volta, a fila é sincronizada. O STM32 continua controlando a válvula localmente independente do broker — a segurança da água não depende de conectividade.

---

## GLOSSÁRIO RÁPIDO — FALE ESSES TERMOS SEM TRAVAR

| Termo | Pronúncia / O que é |
|-------|---------------------|
| LiFePO4 | Lítio-Ferro-Fosfato (não "lifepô quatro") |
| MPPT | M-P-P-T (cada letra) |
| ORP | O-R-P (cada letra) |
| NB-IoT | N-B-IoT (N-B-Aiot) |
| TDS | T-D-S (cada letra) |
| MQTT | M-Q-T-T (em inglês: "em kiu tí tí") |
| STM32 | "S-T-M trinta e dois" |
| ESP32-S3 | "E-S-P trinta e dois S três" |
| CRC-16 | "C-R-C dezesseis" |
| UART | "U-A-R-T" (cada letra) |
| OTA | "O-T-A" (cada letra) |
| BOM | "Bill of Materials" ou "bom" como em inglês |
| QoS | "Q-o-S" |
| eSIM | "i-SIM" ou "e-SIM" |
| CONAMA 357 | "Co-na-ma trezentos e cinquenta e sete" |

---

## CHECKLIST FINAL DE ESTUDO

Você está pronta quando conseguir responder SEM OLHAR:

- [ ] Explicar o modelo de barreiras múltiplas com a analogia do HACCP
- [ ] Explicar por que dois MCUs sem usar a palavra "RTOS" primeiro
- [ ] Explicar o que é MQTT sem usar a palavra "protocolo" como se ela explicasse tudo
- [ ] Explicar LTE-M vs NB-IoT vs 2G: quando cada um entra e por quê
- [ ] Dizer o que acontece quando uma unidade para de responder (3 diagnósticos)
- [ ] Explicar rollout canário em menos de 1 minuto
- [ ] Justificar por que ORP e não cloro residual direto
- [ ] Justificar LiFePO4 vs lead-acid (chumbo)
- [ ] Citar Sharpe et al. (2022) e o que eles encontraram
- [ ] Citar os Planos de Segurança da Água da OMS (2004)
- [ ] Dizer o custo total e o ROI em uma frase

---

*Raquel · 2026 · Desafio Wara — Trilha Eletrônica e IoT*
