# Repetidor nice!nano / TENSTAR nRF52840 + DX-LR30

Integração sobre LusoFW 2026.11.1-rc2 (base 85eb123), a partir da variante
local `../luso/variants/nicenano_dx_lr30`. O projeto de origem não é alterado.
Só o alvo repetidor foi portado; companion e imagens experimentais não estão incluídos.

## Hardware preservado

| Sinal | GPIO nRF52840 | Índice Arduino |
| --- | --- | --- |
| SCK | P1.11 | 12 |
| MOSI | P1.15 | 14 |
| MISO | P0.02 | 15 |
| NSS | P1.13 | 13 |
| BUSY | P0.29 | 16 |
| DIO1 | P0.20 | 3 |
| RESET rádio | P0.22 | 4 |
| TXEN | P0.24 | 5 |
| RXEN | P0.17 | 2 |
| Alimentação ME6217 | P0.13 | 21 |

DIO2 como comutador RF e TCXO por DIO3 desativados. TXEN/RXEN ativos a nível
alto, controlados pelo RadioLib. Alimentação ativada 10 ms antes do rádio.
I²C inicializado em P1.00 (SDA) e P0.11 (SCL). Sem ecrã, GPS ou sensores externos.
Relógio de baixa frequência RC, como na variante de origem.

A tensão reportada é VDDH/5, média de oito amostras de 12 bits; com USB ligado
pode representar a alimentação e não a tensão da bateria. `battery` mostra
VDDH e presença de VBUS. `powerregs`, apenas pela CLI local, lê REGOUT0,
DCDCEN0, DCDCEN e MAINREGSTATUS sem os alterar.

Valores iniciais de rádio: 869,618 MHz, BW 62,5 kHz, SF7, CR4/6 e 14 dBm
no SX1262 (não representa potência calibrada à saída do módulo DX-LR30).
O ambiente remove o SF8 herdado. Preferências gravadas podem substituir
estes valores; a lógica de regiões automáticas da nova base é mantida.

## Compilar e gerar os ficheiros

```powershell
pio run -e nicenano_dx_lr30_repeater
pio run -e nicenano_dx_lr30_repeater -t create_uf2
```

Ficheiros em `.pio/build/nicenano_dx_lr30_repeater/`:

- `firmware.zip`: pacote DFU de aplicação para Nordic DFU por BLE.
- `firmware.uf2`: aplicação para instalação por USB/UF2.
- `firmware.hex` e `firmware.elf`: aplicação e símbolos para inspeção.

O primeiro comando gera o ZIP; o segundo gera explicitamente o UF2.
Não há porta COM fixa nem alteração do alvo predefinido do projeto.

## Bootloader e dados

Mantém-se o bootloader OTAFIX existente. O pacote DFU deve conter apenas
aplicação e requer S140 6.1.1 (FWID 0x00B6). Não inclui SoftDevice ou bootloader.
O linker reserva a aplicação em [0x26000, 0xD4000), máximo 712704 bytes;
a área ExtraFS fica fora da imagem.

A base mantém `start ota` por BLE quando o bootloader não é GDFU.
O guia da origem regista Nordic DFU, anúncio `PROM_DFU` e PRN de 5 pacotes
como testados com o bootloader existente. Selecionar o ZIP sem descomprimir.
Não utilizar o binário ProMicro oficial nesta montagem.

A atualização da aplicação não instala GDFU. O bootloader GDFU requer uma
adaptação separada de pinout, TXEN/RXEN, TCXO, DIO2 e limites de flash.

A preservação física de ExtraFS não impede migrações de preferências:
a base nova altera adverts, hashes de caminhos, loops, CAD e regiões.
Guardar a configuração/identidade antes do primeiro ensaio de atualização.

## Validação em bancada pendente

Confirmar arranque e receção/transmissão com o SX1262, tensão VDDH com e sem
USB, identidade/configuração após migração e atualização BLE com o novo ZIP.
Compilar não valida alimentação sob carga, RF nem recuperação de DFU interrompido.
Após uma atualização bem-sucedida, o guia da origem recomenda desligar USB
e bateria e voltar a alimentar.
## Resultado da compilação de integração (6 de dezembro de 2026)

- `pio run -e nicenano_dx_lr30_repeater`: sucesso; ZIP DFU gerado.
- `pio run -e nicenano_dx_lr30_repeater -t create_uf2`: sucesso.
- Flash: 325064 / 712704 bytes (45,6%); RAM estática: 33252 / 235520 bytes (14,1%).
- HEX verificado: dados apenas em [0x26000, 0x755C8), abaixo de ExtraFS.
- ZIP verificado: apenas aplicação, FWID requerido 0x00B6; binário igual ao HEX.
- UF2 verificado: 1270 blocos, família 0xADA52840, conteúdo correspondente ao HEX
  e endereços contidos na região de aplicação.
- SHA-256 do ZIP desta compilação:
  `9a808268e15815522a056cea8b4e9f7b7164c0d2e93abfc4544c28c7c83a6d98`.

Sem upload para hardware. Os ensaios em bancada acima continuam pendentes.