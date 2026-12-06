# Roteiro de Bring-Up — Colibri H743 (Rev 1.0)

## Equipamentos Necessários
* Multímetro digital (escalas de continuidade/resistência e tensão DC)
* Cabo USB-C de dados (preferencialmente ligado a um hub USB com proteção)
* Fonte de bancada ajustável com limite de corrente (ou bateria 3S + *Smoke Stopper*)
* Cartão MicroSD formatado em **FAT32**
* Computador Linux com `dfu-util`, `STM32_Programmer_CLI` (ou `openocd`) e *Mission Planner* / *QGroundControl* / *MAVProxy*
* *(Opcional)* Osciloscópio / analisador lógico e gravador ST-Link V2 (para interface `SWD`)

---

## Fase 0 — Inspeção Visual (Placa Desenergizada)
Antes de encostar qualquer cabo ou ponta de prova:

1. **Orientação do Pino 1 (Lupa / Câmera macro):** Conferir o chanfro/ponto de pino 1 de todos os CIs sem terminais visíveis:
   * `U2` (`STM32H743VIT6`)
   * `U3` (`MP9943GQ-Z` — BEC 5 V)
   * `U4` e `U5` (`IIM-42652-P` — IMUs 1 e 2)
   * `U6` (`LPS22DF` — Barômetro)
   * `U1` (`MIC5219-3.3YM5` — LDO 3,3 V)
2. **Polaridade de Diodos e LEDs:** Conferir a faixa de cátodo de `D2` (`1N5819WS`), `D4`, `D5` (`SS34`) e a polaridade dos LEDs `D1` e `D3`.
3. **Soldagem:** Verificar se não há pontes de estanho nos pinos finos do `STM32H743` ou no conector `USB-C`.

---

## Fase 1 — Testes a Frio (Multímetro em Continuidade / Resistência)
Com a placa totalmente desligada e **nenhum cabo ou cartão SD inserido**, medir a resistência entre `GND` e cada barramento:

| Ponto de Medição | Referência | Resultado Esperado | O que valida |
| :--- | :--- | :--- | :--- |
| `VIN_PAD (+)` | `GND (-)` | **Sem curto** ($> 10\text{ k}\Omega$ após carregar capacitores) | Entrada de bateria e entrada de `U3` (`MP9943`) |
| Barramento `5V` (saída de `L2`) | `GND` | **Sem curto** ($> 1\text{ k}\Omega$) | Saída do BEC 5 V e diodo `D5` |
| Barramento `3V3` (pino 5 de `U1`) | `GND` | **Sem curto** ($> 500\text{ }\Omega$) | LDO 3,3 V, MCU e sensores |
| `USB_VBUS` (cátodo de `D2`) | `GND` | **Sem curto** ($> 5\text{ k}\Omega$) | Isolamento da porta USB-C |
| Capacitores `VCAP` (`C3` / `C4`) | `GND` | **Sem curto** ($> 1\text{ k}\Omega$) | Regulador interno do núcleo do STM32H7 |

> **Regra de parada:** Se qualquer linha acusar curto ($< 50\text{ }\Omega$), **não energize a placa** antes de localizar e remover a ponte de solda.

---

## Fase 2 — Energização Lógica via USB-C (Domínio de 3,3 V)
**Condição:** Sem bateria na entrada `VIN_PAD` e sem nenhum conector JST plugado.

1. Conecte apenas o cabo **USB-C** ao computador.
2. **Teste térmico imediato:** Encoste levemente o dedo sobre `U1`, `U2`, `U4`, `U5` e `U6` nos primeiros 5 segundos. Todos devem permanecer frios. Se qualquer CI aquecer rapidamente, desconecte o cabo na hora.
3. **Medição das tensões (Multímetro DC):**
   * **Entrada de `U1` (`USB_VBUS` após `D2`):** esperado **`4,60 V` a `4,85 V`** (5 V menos a queda do diodo Schottky `1N5819WS`).
   * **Saída de `U1` (linha `3V3`):** esperado **`3,27 V` a `3,33 V`**.
   * **Pinos `VCAP` (`C3` / `C4`):** esperado **`1,10 V` a `1,25 V`** (confirma que o regulador interno *LDO/SMPS* do `STM32H743` inicializou o núcleo corretamente).

---

## Fase 3 — Modo DFU e Gravação do Firmware (Bootloader + ArduPilot)

1. **Entrar em modo DFU:**
   * Mantenha o botão **`BOOT0`** pressionado.
   * Dê um toque no botão **`NRST`** (ou desconecte e reconecte o cabo USB-C mantendo `BOOT0` pressionado).
   * Solte o botão **`BOOT0`**.
2. **Verificar reconhecimento no Linux:**
   ```bash
   lsusb | grep -i stm
   # Esperado: ID 0483:df11 STMicroelectronics STM Device in DFU Mode
   ```
3. **Gravar o Bootloader (`ColibriH743_bl.bin`):**
   ```bash
   dfu-util -a 0 -s 0x08000000:leave -D ColibriH743_bl.bin
   ```
4. **Gravar o Firmware Principal (`arducopter.apj`):**
   * Após o reset, a placa deve enumerar como porta serial USB (`/dev/ttyACM0`).
   * Carregue o `arducopter.apj` via *Mission Planner*, *QGroundControl* ou script `Tools/scripts/uploader.py` do ArduPilot.
   * **Resultado esperado:** O LED de status (`D1` / `PD0`) começa a piscar indicando execução do ArduPilot.

---

## Fase 4 — Validação dos Sensores Internos e MicroSD (Ainda no USB)
Conecte a Ground Control Station (GCS) na porta serial USB da placa e valide:

1. **IMUs Duplas (`U4` IIM-42652 no `SPI3` e `U5` IIM-42652 no `SPI1`):**
   * Incline a placa nos eixos **Roll** (direita/esquerda), **Pitch** (nariz para cima/baixo) e **Yaw** (rotação horizontal) e confirme se o horizonte artificial do HUD acompanha fisicamente o movimento da placa (valida a diretiva `ROTATION_*` no `hwdef.dat`).
   * Confira nos parâmetros `INS_ACC_ID` e `INS_ACC2_ID` se ambas as IMUs foram detectadas com valores diferentes de `0`.
2. **Barômetro (`U6` LPS22DF no `SPI1`):**
   * Verifique se a leitura de altitude barométrica está estável (variação $< \pm 0,3\text{ m}$ em repouso) e responde ao elevar a placa ou soprar levemente sobre o furo do sensor.
3. **Slot MicroSD (`SDMMC1`):**
   * Desconecte o USB, insira um cartão MicroSD formatado em **FAT32** e reconecte o USB.
   * Confirme que não aparece mensagem de erro `Logging failed` ou `No SD card` no console da GCS.
   * Ao remover o cartão e ler no PC, deve existir a pasta `/APM/LOGS` com um arquivo `.BIN` gravado.

---

## Fase 5 — Energização da Etapa de Potência (BEC 5 V e Leitura `BATT_V`)
**Condição:** Desconecte o cabo USB-C antes de ligar a alimentação principal.

1. Configure a fonte de bancada para **`12,0 V`** com **limite de corrente em `0,30 A` (`300 mA`)**.
2. Conecte os cabos da fonte nos pads **`VIN_PAD (+)`** e **`GND (-)`**.
3. **Verificação de consumo e tensões:**
   * **Corrente na fonte de bancada (sem periféricos):** esperado entre **`60 mA` e `130 mA`** em `12 V`.
   * **Saída do regulador `MP9943GQ-Z` (`L2` / rail `5V`):** esperado **`5,05 V` a `5,12 V`** (valor nominal calculado: `5,09 V`).
   * **Saída do LDO `MIC5219` (rail `3V3`):** esperado **`3,30 V`**.
   * **Pino 2 da `USART1` (`12V / VBAT`):** esperado tensão da fonte menos queda de `D4` (~`11,6 V`).
4. **Teste de coexistência USB + Bateria (Proteção `D2`):**
   * Com os `12 V` ligados na fonte de bancada, conecte também o cabo **USB-C** no computador.
   * O computador não pode acusar surto de corrente na porta USB e a tensão no rail `5V` deve permanecer estável em ~`5,09 V`.
5. **Calibração da leitura de tensão (`BATT_V` em `PC2_C`):**
   * Na GCS, configure `BATT_MONITOR = 4` e `BATT_VOLT_MULT = 11.0`.
   * A tensão exibida na telemetria deve bater com a tensão real da fonte de bancada dentro de $\pm 0,1\text{ V}$. Varie a fonte entre `10 V` e `16 V` para confirmar a linearidade.

---

## Fase 6 — Validação dos Conectores Externos (Um Periférico por Vez)
Desligue sempre a alimentação antes de plugar qualquer chicote JST e confira a ordem dos fios (`VCC`, `GND`, `TX`, `RX`, `SDA`, `SCL`) antes de energizar:

1. **Receptor RC (`USART6`):** Ligue o receptor ELRS/CRSF (`SERIAL6_PROTOCOL = 23`), vincule ao rádio e confirme a movimentação dos canais na aba *Radio Calibration*.
2. **Módulo GPS + Bússola (`UART8` + `I2C1`):** Leve próximo à janela e confirme aquisição de satélites (`GPS: 3D Fix`) e resposta da bússola externa (`COMPASS_DEV_ID`).
3. **Saídas de Motor (`PWM1` a `PWM4`):** Teste os sinais DShot/PWM na aba *Motor Test* (com osciloscópio ou ESC conectado **sem hélices**).
4. **LED WS2812 (`PB7`):** Ligue uma fita endereçável no pino `TIM17_CH1_LED` e valide a mudança de cores conforme o status de armar/GPS.
5. **Barramentos auxiliares:** Validar conforme uso os conectores `USART1` (VTX), `UART4` (Tel1), `UART7` (Tel2), `USART3`, `SPI4`, `I2C4` e pino de corrente do `ADC`.

---

## Critério de Aprovação Final (Sign-Off)
* [ ] Todas as tensões (`3V3`, `5V`, `VCAP`) dentro de $\pm 2\%$ do nominal
* [ ] Corrente em repouso em 12 V abaixo de `150 mA` sem aquecimento anormal
* [ ] Bootloader + ArduPilot gravados via USB-C DFU
* [ ] `IMU1`, `IMU2` e `LPS22DF` reconhecidos com orientação correta dos eixos
* [ ] Gravação de logs `.BIN` funcionando no cartão MicroSD
* [ ] Leitura de tensão `BATT_V` calibrada e testada sob alimentação simultânea USB + Bateria
