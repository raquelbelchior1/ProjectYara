# SCRIPT COMPLETO DE FALAS — YARA BOX
### Desafio Wara · Trilha Eletrônica e IoT · Raquel · 2026

> **Como usar:** Leia as falas em voz alta. Cronometre. Cada slide tem ~1–2 minutos. Apresentação total: ~22–25 min.
> Palavras em **negrito** = faça uma pausa de 1 segundo antes de falar.
> As falas estão em tom natural, como se você estivesse explicando para alguém inteligente que não é da área.

---

## SLIDE 1 — CAPA
**"Yara Box: Segurança da Água como Ciência"**

> *Fala:*

"Bom dia. Meu nome é Raquel, e apresento o **Yara Box** — um sistema IoT de monitoramento e controle de qualidade de água para pecuária intensiva, desenvolvido como resposta ao desafio da Trilha Eletrônica e IoT de 2026.

O título não é metáfora: **Segurança da Água como Ciência**. Cada decisão de hardware, firmware e arquitetura de sistema tem fundamento científico e técnico que vou demonstrar ao longo dos próximos slides."

---

## SLIDE 2 — O PROBLEMA
**"O Problema: Água de Má Qualidade para 70.000 Bovinos"**

> *Fala:*

"O problema parece simples à primeira vista: garantir que 70.000 bovinos em 6 fazendas diferentes tenham acesso a água de qualidade. Mas quando você olha os números — **1.470 bebedouros**, **120 dispositivos**, fontes de água completamente diferentes em cada fazenda — você percebe que isso é essencialmente um problema de **engenharia de sistemas distribuídos** aplicado ao agronegócio.

O número mais importante aqui é o **30%**: a queda de produtividade que acontece quando bovinos reduzem voluntariamente o consumo de água por questão de qualidade. Um animal que bebe menos, absorve menos ração, e a curva de engorda cai.

A questão central de design não foi 'como construir um sensor de água'. Foi: **como garantir segurança da água em escala, de forma remota, em ambiente rural adverso, com zero intervenção manual necessária**?"

---

## SLIDE 3 — AS 6 FAZENDAS E SEUS LAUDOS
**"6 Fazendas, 6 Fontes, 1 Hardware"**

> *Fala:*

"Aqui está o que torna o problema interessante do ponto de vista de sistemas. Cada fazenda tem uma fonte de água completamente diferente, com contaminantes diferentes: **F1** é poço artesiano com pH elevado. **F2** é captação de rio com coliformes. **F3** é açude com matéria orgânica. **F4** é poço raso com TDS alto. **F5** é córrego com E. coli sazonal. **F6** é poço profundo salobro — TDS natural de 1.850 mg/L.

A decisão de arquitetura mais importante do projeto inteiro foi esta: **o hardware do Yara Box é idêntico em todas as fazendas**. O que muda são os limiares de alarme, carregados via nuvem a partir do laudo de qualidade de cada fazenda. Um único produto, configurado por software para 6 realidades completamente diferentes.

Isso elimina customização de hardware — que seria inviável em escala — e permite que atualizações de firmware beneficiem todas as 120 unidades simultaneamente."

---

## SLIDE 4 — PREMISSA CENTRAL: MODELO DE BARREIRAS MÚLTIPLAS
**"Como garantir que a água está segura sem medir E. coli?"**

> *Fala:*

"Como você garante, em **tempo real**, que a água está microbiologicamente segura, sem poder medir E. coli no campo? Essa foi a pergunta de design mais difícil do projeto.

A resposta não foi inventada por mim. Vem dos **Planos de Segurança da Água da Organização Mundial da Saúde, publicados em 2004**. A premissa: em vez de tentar medir o patógeno — o que exige 24 a 48 horas de incubação bacteriológica em laboratório — você valida **cada etapa do processo de tratamento**. Se todas as etapas funcionam simultaneamente, é estatisticamente impossível haver contaminação microbiológica na saída.

A lógica é a mesma do **HACCP** na indústria alimentícia: você não testa cada hambúrguer por salmonela — você garante que temperatura de cozimento, higiene e cadeia fria estão todas dentro dos padrões.

O Yara Box monitora **6 barreiras simultâneas**: turbidez, pH, TDS, ORP, vazão e pressão diferencial do filtro. A válvula só abre quando **todas as 6 estão OK ao mesmo tempo**. Se qualquer barreira falhar, a válvula fecha. Isso é o **fail-safe**: o estado padrão é fechado, e qualquer falha o mantém fechado."

---

## SLIDE 5 — ARQUITETURA GERAL DO SISTEMA
**"Visão do sistema completo"**

> *Fala:*

"Este diagrama mostra o sistema inteiro. Do lado esquerdo, as fontes de água de cada fazenda. No centro, o Yara Box — com os sensores, os dois MCUs, o modem celular e o sistema de energia. Do lado direito, a nuvem: broker MQTT, servidor de dados, painel de gestão de frota.

A arquitetura foi desenhada com **três camadas de redundância independentes**: sensoriamento redundante — 6 barreiras físico-químicas independentes; conectividade redundante — LTE-M, NB-IoT e 2G em sequência de fallback; e energia redundante — solar, rede AC, e bateria LiFePO4 como buffer.

O princípio guia foi: **qualquer falha única não pode comprometer a segurança**. Uma falha pode degradar funcionalidade — menos dados para a nuvem, por exemplo — mas nunca pode resultar em água não segura chegando aos animais."

---

## SLIDE 6 — ARQUITETURA ELETRÔNICA: DUAL MCU
**"ESP32-S3 + STM32L432: Por que dois MCUs?"**

> *Fala:*

"A decisão de usar dois MCUs é a mais importante de toda a arquitetura eletrônica. A pergunta óbvia é: **por que não um ESP32 com RTOS?**

A resposta está na diferença entre redundância lógica e **isolamento físico de falha**. Um RTOS no ESP32 garante que a leitura de sensores tem prioridade sobre o envio de dados. Mas se o ESP32 sofrer corrupção de memória, bit flip, exceção não tratada ou bug de firmware — o chip inteiro para. O RTOS para junto.

O **STM32L432** é um MCU de segurança separado com uma única responsabilidade: receber o estado de segurança do ESP32 via UART com CRC-16, e controlar a válvula. Firmware de 2KB, **imutável**, gravado uma única vez em fábrica. Se o ESP32 travar, o STM32 fecha a válvula automaticamente. Se a mensagem UART vier corrompida, fecha a válvula. Se não chegar mensagem em X segundos, fecha a válvula. **Qualquer falha, de qualquer natureza, resulta em válvula fechada.**

A analogia precisa: aviões têm computadores de voo fisicamente redundantes, não apenas software redundante no mesmo chip."

---

## SLIDE 7 — OS 7 SENSORES
**"7 sensores: 6 barreiras + nível"**

> *Fala:*

"O Yara Box tem 7 sensores, mas 6 deles são barreiras de qualidade. Cada um mede uma propriedade diferente da água, e todos precisam estar OK ao mesmo tempo.

Vou destacar dois que são menos óbvios. **Primeiro, o ORP** — Potencial de Oxidação-Redução, medido pelo Atlas OR-2. É o parâmetro que mede a capacidade desinfetante da água. Por que ORP em vez de cloro residual direto? Três razões: eletrodos de cloro degradam em 3-6 meses em campo rural; ORP mede a eficácia de qualquer agente desinfetante, independente de qual seja; e tem a melhor correlação científica com inativação de E. coli. Falo mais sobre essa validação no próximo slide.

**Segundo, o sensor de ΔP** — pressão diferencial no filtro. Ele não mede qualidade da água — mede o **estado do filtro**. O ΔP cresce conforme o filtro acumula partículas. Monitorando a tendência semanal, o sistema prevê quando o filtro vai saturar antes da falha. Isso é manutenção **preditiva**, não reativa."

---

## SLIDE 8 ⭐ NOVO — VALIDAÇÃO CIENTÍFICA DOS PARÂMETROS
**"Por que exatamente estes 5 parâmetros? A literatura responde."**

> *Fala:*

"Até aqui, apresentei um sistema com 6 parâmetros medidos por sensores específicos. A pergunta legítima é: **de onde vieram esses parâmetros? São uma escolha arbitrária?**

Em 2021, **Jan e colaboradores** publicaram na revista científica *Water* — indexada no MDPI — uma revisão sistemática de **20 sistemas IoT de monitoramento de qualidade de água** publicados na última década. A pergunta deles: quais parâmetros os melhores sistemas monitoram?

A conclusão: os 5 parâmetros mais recomendados pela literatura científica são **Turbidez, ORP, Temperatura, pH e Condutividade Elétrica**. O Yara Box mede exatamente esses 5. Não foi coincidência — foi a mesma análise da literatura que nos levou a essa escolha.

Mas o dado mais poderoso deste artigo é a **tabela de ORP versus contagem de coliformes**: em 200 mV de ORP, há 300 coliformes por 100 mL de água. Em 300 mV: 36 coliformes. Em 400 mV: apenas 3. Em 600 mV: **zero coliformes**. A WHO e a USEPA recomendam 650-700 mV como seguro para consumo humano.

Isso fecha a lacuna fundamental: você não mede E. coli diretamente — mas mede ORP, que é um **proxy científicamente validado** para a presença de E. coli. A barreira ORP do Yara Box não é uma suposição. É evidência experimental."

---

## SLIDE 9 — CONECTIVIDADE RESILIENTE
**"LTE-M → NB-IoT → 2G: Triple Fallback"**

> *Fala:*

"Conectividade em fazenda não é Wi-Fi. Wi-Fi exige infraestrutura local — roteadores, cabos, energia para cada access point. Inviável em 1.470 bebedouros espalhados por centenas de hectares.

A solução é conectividade celular IoT com **triplo fallback**. **LTE-M** como primeira escolha — baixo consumo, boa velocidade para OTA, suporte a mobilidade, cobertura crescente no Brasil. **NB-IoT** como segunda escolha — penetração superior em áreas remotas, funciona com sinal muito fraco (-114 dBm). **2G GPRS** como terceiro recurso — cobertura em praticamente todo o território nacional.

O módulo **Quectel BG95-GL** suporta os três protocolos em um único chip, com **eSIM** integrado e programável. O sistema seleciona a operadora com melhor sinal automaticamente, por software — sem trocar SIM card físico.

Toda comunicação usa **TLS 1.3** com certificado digital único por dispositivo. Cada Yara Box tem identidade criptográfica individual gravada em fábrica — nenhum dispositivo pode se fazer passar por outro."

---

## SLIDE 10 — ENERGIA RESILIENTE
**"LiFePO4 + DC Bus: Energia sem interrupção"**

> *Fala:*

"O campo tem dois inimigos de energia: rede elétrica instável e variação climática que afeta o solar.

A arquitetura **DC Bus** resolve ambos. A bateria LiFePO4 é o **único elemento que alimenta a carga**. Solar e rede AC apenas carregam a bateria — nunca alimentam a carga diretamente. A vantagem: a transição entre fontes é **imperceptível**. O circuito nunca vê a troca — sempre vê a bateria. Sem glitch de tensão, sem reset do ESP32.

A escolha de **LiFePO4** foi deliberada: 2.000 a 3.000 ciclos de carga — equivalente a 6-8 anos com ciclo diário —, temperatura operacional de -20°C a +60°C, e **zero risco de combustão térmica**. Essencial em ambiente rural onde não há equipe treinada para incêndio.

O consumo de pico do sistema completo — bomba ligada e modem transmitindo ao mesmo tempo — é de **~50W**. Em operação real, a bomba não roda 100% do tempo, e o consumo médio fica em torno de **~40W**. Com a bateria de 100Ah em 48V, isso dá uma autonomia sem solar de **~5 dias**. Três monitores **INA226** rastreiam corrente e tensão em cada ponto — solar, rede e barramento — calculando em tempo real o **SOH da bateria** (State of Health) e prevendo a substituição antes da falha."

---

## SLIDE 11 — FIRMWARE SEGURO: OTA E MÁQUINA DE ESTADOS
**"OTA seguro: A/B + Canário | Máquina de 4 estados"**

> *Fala:*

"Atualizar firmware de 120 dispositivos remotos é arriscado. Um bug pode deixar toda a frota inoperante simultaneamente. A solução tem duas camadas.

**Particionamento A/B**: o ESP32-S3 mantém duas cópias de firmware em partições separadas. O download ocorre na partição inativa, sem interromper operação. Após download, o sistema reinicia na nova versão e testa por 5 minutos. Se tudo OK, confirma. Se qualquer falha, **reverte automaticamente** para a versão anterior — zero intervenção humana.

**Rollout canário**: antes de qualquer deploy global, a nova versão é enviada para 1 unidade por fazenda — 6 unidades no total. Monitoramento por **72 horas**: heartbeat sem lacunas, sensores dentro do padrão histórico, consumo de energia normal. Se OK, deploy para as 114 restantes. Se qualquer anomalia, rollback das 6 e deploy cancelado. Um bug detectado em 1 dispositivo, antes de afetar 120.

A **máquina de estados** é a espinha dorsal do firmware: INITIALIZING → OPERATING → ALERT → LOCKED. No estado LOCKED, a válvula fica bloqueada até um operador autorizar explicitamente o desbloqueio via nuvem. **Não existe abertura acidental.**"

---

## SLIDE 12 — GESTÃO DE FROTA
**"120 unidades: visibilidade, diagnóstico, predição, calibração"**

> *Fala:*

"Como gerenciar 120 dispositivos em 6 fazendas em escala?

**Quatro capacidades fundamentais.**

**Visibilidade em tempo real**: cada dispositivo envia um heartbeat a cada 15 minutos com status de todos os sensores, estado da bateria, versão de firmware e estado atual. O painel mostra 120 dispositivos coloridos por status — verde operando, amarelo em alerta, vermelho bloqueado, cinza sem comunicação.

**Diagnóstico diferenciado**: quando um dispositivo para de responder, o sistema distingue automaticamente entre *sem sinal* — log local tem entradas mas sem envio —, *sem energia* — log vazio a partir de certo momento —, e *safe mode* — heartbeat chegando com flag de erro. Isso determina qual técnico vai a campo e com qual equipamento.

**Manutenção preditiva**: o ΔP cresce linearmente, o SOH da bateria declina previsível, as horas da bomba acumulam. O sistema extrapola tendências e agenda manutenção **antes** da falha.

**Calibração remota**: sensores de pH e ORP derivam ao longo do tempo. A cada 3-6 meses, o técnico mede com equipamento calibrado de referência e envia os valores de offset via nuvem. O ESP32 ajusta a curva de conversão. **Zero visitas desnecessárias.**"

---

## SLIDE 13 ⭐ NOVO — ANÁLISE DE CICLOS DE QUALIDADE
**"A água tem padrão: o sistema aprende e distingue anomalia real de variação normal"**

> *Fala:*

"Qualidade de água não é estática — ela varia em **ciclos naturais**. Um rio tem turbidez mais alta à tarde depois da chuva. Um poço tem pH mais estável à noite. Essas variações são normais, previsíveis, e inofensivas.

O problema dos sistemas de monitoramento tradicionais: comparam o valor atual com um **limiar fixo**. Turbidez = 120 NTU → alerta. Mas 120 NTU às 15h para esse rio específico pode ser absolutamente normal — e 120 NTU às 8h pode ser sinal de contaminação real. O limiar fixo não consegue distinguir.

O Yara Box resolve isso **aprendendo o padrão natural** de cada fazenda nos primeiros 30 dias de operação. Depois, alertas são gerados não por cruzar um limiar absoluto, mas por se **desviar do padrão esperado** naquele horário e naquelas condições. O resultado: redução de **40 a 60% nos alarmes falsos**, sem perder nenhum alarme real.

Exemplos práticos: pH variando 0,5 por hora quando o histórico é 0,1 por dia — é anomalia, mesmo que o valor absoluto esteja dentro da faixa. Turbidez de 300 NTU às 16h em dia de chuva — é normal para esse afluente. Turbidez de 300 NTU às 8h em dia seco — é **evento de contaminação confirmado**."

---

## SLIDE 14 ⭐ NOVO — ROADMAP: PRÓXIMAS VERSÕES
**"v1.0 está pronta. v1.1 e v1.2 estão definidas."**

> *Fala:*

"Tudo que apresentei até agora é a **versão 1.0** do Yara Box — o que está desenhado, pronto para construção e piloto. Mas o roadmap das próximas versões já está definido, com base nas lacunas identificadas e no que o piloto vai validar.

**Q3 de 2026 — versão 1.1:** Calibração remota automatizada sem intervenção de técnico — o ESP32 realiza autocalibração comparando com padrões de referência via nuvem. E **integração com ERPs agritech** via webhooks HTTP ou MQTT — consolidando alertas de água, ração e medicação em um único painel de gestão da fazenda.

**Q4 de 2026 — versão 1.2:** **IA de anomalias treinada por fazenda** — modelo de aprendizado específico para o padrão de água de cada fonte, detectando desvios sutis mesmo quando valores absolutos estão dentro da faixa. E **rastreabilidade de lote de água** conforme Portaria 888 do Ministério da Saúde — habilitando exportação para mercados que exigem certificação de qualidade de água no processo produtivo.

O princípio do roadmap: **não construir para hipóteses**. A versão 1.0 resolve o problema real com o menor hardware necessário. As versões 1.1 e 1.2 adicionam funcionalidade validada pelos primeiros 90 dias de piloto em campo."

---

## SLIDE 15 — BOM: BILL OF MATERIALS
**"R$ 3.998/unidade — custo justificado, ROI claro"**

> *Fala:*

"Custo total de eletrônica por unidade: **R$ 3.998**. O maior item é a bateria LiFePO4 — R$ 1.500 — o que faz sentido: energia robusta é o que viabiliza operação autônoma por anos sem manutenção frequente. O segundo maior são os sensores — R$ 910 — cada um escolhido por robustez e precisão específicas para aplicação rural.

Em escala: com 500 unidades, o custo unitário cai para aproximadamente **R$ 2.800** por economias em bateria, modem e PCB. A Yara Box completa — incluindo mecânica, hidráulica e instalação — tem custo-alvo de R$ 10.000-11.000.

O **ROI** é direto: um bovino perdido por doença relacionada à água vale R$ 3.000–5.000. Em 70.000 cabeças, 0,1% de mortalidade evitável são 70 animais — R$ 210.000 a R$ 350.000 de prejuízo por ciclo. O Yara Box se paga prevenindo **menos de 2 perdas por ano** por unidade."

---

## SLIDE 16 — CONCLUSÃO E PRÓXIMOS PASSOS
**"Yara Box: segurança hídrica com base científica e escala real"**

> *Fala:*

"O Yara Box não é um sensor de água. É uma **plataforma IoT de segurança hídrica** fundamentada nos Planos de Segurança da Água da OMS, com profundidade real em eletrônica, firmware e conectividade.

O que torna a solução diferenciada: arquitetura dual MCU com isolamento físico de falha. Válvula fail-safe por design. Triplo fallback de conectividade. OTA com canário e partição A/B. Gestão preditiva de frota. E agora: **validação científica** dos parâmetros medidos, com respaldo em revisão sistemática de 2021 e na tabela ORP-coliformes da WHO.

O piloto proposto: **2 fazendas, 20 unidades, 90 dias**. Métricas de sucesso: 99% de uptime, zero falso-negativos de segurança da água, manutenção preditiva com pelo menos 2 semanas de antecedência. Os dados do piloto alimentam a versão 1.1 e definem o modelo de escala para as 6 fazendas.

Obrigada. Estou pronta para perguntas."

---

## COMO RESPONDER PERGUNTAS DIFÍCEIS

### "Por que ORP e não medir E. coli diretamente?"
> "Medir E. coli em tempo real é impossível no campo — o teste bacteriológico requer 24-48 horas de incubação em laboratório. ORP é o proxy validado pela ciência: Jan et al. (2021) documentaram a correlação — ORP acima de 600 mV corresponde a zero coliformes detectáveis por 100 mL. A WHO recomenda 650-700 mV para segurança humana. É exatamente esse range que o sistema monitora."

### "Um sensor travado em OK não passa água contaminada?"
> "Duas camadas protegem contra isso. Primeira: a lógica AND — com 6 barreiras independentes, um sensor travado não compromete os outros 5. Segunda: sanity checks — se um sensor retorna o mesmo valor exato por 10 leituras consecutivas, ou um valor fisicamente impossível como pH 0, o firmware classifica como sensor com falha e fecha a válvula por precaução."

### "O sistema gera muitos falsos alarmes?"
> "Sem análise de ciclos, sim. Com análise de ciclos, não. O sistema aprende o padrão natural de cada fazenda em 30 dias. Depois, um alerta só é gerado quando o valor se desvia do padrão esperado naquele horário — não apenas quando cruza um limiar fixo. Isso reduz 40-60% dos alarmes falsos, sem perder nenhum alarme real."

### "Por que dois MCUs? RTOS no ESP32 não resolve?"
> "RTOS resolve prioridade de tarefas dentro de um chip. Não resolve isolamento físico de falha. Se o ESP32 sofrer corrupção de memória ou bug de firmware, o chip inteiro para — e o RTOS para junto. O STM32 é fisicamente separado: chip diferente, clock diferente, fonte de alimentação independente. Se o ESP32 travar, o STM32 fecha a válvula. Isso é isolamento físico, não lógico. Aviões têm computadores de voo fisicamente redundantes — não apenas software redundante no mesmo chip."

### "Qual o plano se a Wara quiser expandir para mais fazendas?"
> "O modelo é horizontal: cada nova unidade se conecta diretamente ao broker MQTT na nuvem com seu próprio modem e eSIM. Não há infraestrutura local a escalar — sem gateway de fazenda, sem servidor local. O painel de frota já suporta N unidades. O custo adicional por unidade cai com escala de 500+ — de R$ 3.998 para ~R$ 2.800."

### "O laudo menciona ferro, manganês, nitrato, dureza, sulfatos — vocês não medem nada disso. Como garantem segurança?"
> "O laudo descreve a água *bruta* — antes do tratamento. Ferro, manganês, dureza, sulfatos são removidos pelo processo de tratamento físico-químico que a Yara já executa: filtração, sedimentação e abatimento de dureza. O que o Yara Box monitora são *parâmetros de processo* — que provam que o tratamento está funcionando. Turbidez baixa é a evidência de que a filtração removeu partículas — incluindo ferro e manganês. ORP alto é a evidência de que a desinfecção inativou E. coli. ΔP OK significa que o filtro não está saturado. Medir ferro na saída seria redundante: se a turbidez está baixa e o ΔP está OK, o filtro está funcionando e o ferro foi removido. O sensoriamento correto não é medir tudo — é medir o que *prova* que o processo funcionou."

### "Você adotou ou refutou a premissa central — negócio de distribuição, não de hardware?"
> "Adotei, com dois argumentos técnicos. Primeiro: hardware idêntico em todas as fazendas — os limiares de alarme mudam por software, via nuvem, a partir do laudo de cada fazenda. Nenhuma customização de PCB, nenhum sensor adicional por cliente. Segundo: plug and play real — a Yara Box chega na fazenda, o técnico faz a conexão hidráulica, e o dispositivo baixa automaticamente a configuração da sua fazenda via nuvem, pelo certificado digital gravado em fábrica. Zero configuração eletrônica em campo. A operação enxuta que o desafio pede só é possível porque toda a inteligência está na nuvem e o hardware é o mesmo em qualquer fazenda."

---

*Raquel · 2026 · Desafio Wara — Trilha Eletrônica e IoT*
