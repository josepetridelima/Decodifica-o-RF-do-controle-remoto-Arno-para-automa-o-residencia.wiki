

**Projeto:** Decodificação de controle  
**Atualizado em:** 20 de novembro de 2026  
**Escopo:** descobertas consolidadas nas conversas do projeto e nos firmwares de referência disponíveis na pasta do projeto.

## 1. Resumo do resultado

As capturas do controle Arno mostram uma transmissão RF pulsada formada por quadros repetidos. Cada quadro tem um preâmbulo de sincronismo, 15 bits de dados, um pulso extra e um intervalo de separação. Os 15 bits seguem o padrão observado `1110 + DIP de 4 bits + comando de 7 bits`.

Foram identificados os 19 comandos do controle. Todos foram capturados em DIP `0001`; também há capturas raw parciais em DIP `0000`, `0101`, `1010` e `1111`, totalizando 35 combinações botão/DIP nos arquivos existentes.

O firmware de teste fixo em DIP `0001` foi confirmado pelo usuário como funcionando. Foi criada uma versão seguinte com campo de texto para digitar os quatro bits do DIP e recompor os quadros. Essa versão variável ainda não foi compilada nem testada no transmissor.

## 2. Equipamentos e caminhos de sinal

### Captura e análise

Nas conversas, a captura foi feita com um ESP32 Dev Module, receptor CC1101 e leitura pelo Monitor Serial do Arduino IDE. A placa foi conectada por uma ponte USB-serial Silicon Labs CP210x.

O Monitor Serial recebeu sinais continuamente. O usuário observou muito tráfego no apartamento e capturas mais limpas em uma casa no interior. Os registros de overflow são compatíveis com excesso de tráfego/fragmentos no ambiente, mas os próprios logs não identificam a origem de cada transmissão.

### Transmissão

A placa fotografada foi identificada nas conversas como **Sonoff RF Bridge R2 V2.1**. Os arquivos ESPHome disponíveis configuram o alvo como ESP8266 (`esp01_1m`), o pino GPIO5 como saída do transmissor RF e GPIO13 como LED de status invertido. As credenciais de API, OTA e Wi-Fi estão referenciadas com `!secret`; os valores secretos não fazem parte desta documentação.

A captura com CC1101 e a transmissão pelo Sonoff são funções/dispositivos distintos. Capturas de um controle ou de outro transmissor não devem ser misturadas sem anotar qual equipamento originou o sinal.

## 3. Estrutura do quadro observada

Uma sequência raw típica tem 48 intervalos por quadro. As capturas de dois quadros contêm 96 intervalos; capturas de maior duração mostram mais repetições do mesmo comando.

| Posição no quadro | Conteúdo observado | Tamanho |
|---|---|---:|
| 0–15 | Preâmbulo/sincronismo: 8 pares de intervalos | 16 intervalos |
| 16–45 | Dados: 15 pares codificados | 30 intervalos |
| 46 | Pulso extra após os dados | 1 intervalo |
| 47 | Separador/pausa antes do próximo quadro | 1 intervalo |

O segundo quadro ocupa as posições 48–95 com a mesma organização. Nas capturas analisadas, os dois quadros carregam o mesmo conteúdo binário. O preâmbulo é sincronismo; não faz parte dos 15 bits de dados.

A composição dos dados é:

```text
1110 | DIP[3:0] | comando[6:0]
  4  |    4     |     7 bits
```

Exemplos que aparecem nas capturas:

- DIP `0001`, lâmpada (comando `0000010`): `1110 0001 0000010`.
- DIP `0101`, velocidade 1 (comando `0000001`): `1110 0101 0000001`.
- DIP `0000`, velocidade 2 (comando `1101000`): `1110 0000 1101000`.

### Temporizações medidas

Os valores abaixo foram calculados sobre os vetores existentes em `firmware_arno_raw.yaml`: 35 combinações, dois quadros por sequência (70 quadros). São intervalos observados, não limites garantidos para todo controle ou receptor.

| Trecho/símbolo | Intervalo baixo (valor absoluto) | Intervalo alto | Mediana aproximada |
|---|---:|---:|---:|
| Preâmbulo | 859–913 µs | 1.064–1.121 µs | baixo 889 µs; alto 1.093 µs |
| Bit `0` | 376–412 µs | 1.595–1.634 µs | baixo 405 µs; alto 1.604 µs |
| Bit `1` | 1.374–1.423 µs | 582–634 µs | baixo 1.405 µs; alto 604 µs |
| Pulso extra curto | 404–406 µs | — | cerca de 405 µs |
| Pulso extra longo | 1.405–1.410 µs | — | cerca de 1.407 µs |
| Separador/pausa | — | — | magnitude observada de 4.482–7.591 µs |

Nos logs de captura, valor positivo representa nível alto e negativo representa nível baixo. Assim, os pares típicos são `-405 / +1604 µs` para `0` e `-1405 / +604 µs` para `1`. Os valores variam alguns microssegundos entre quadros e capturas.

O pulso extra ocorre depois dos 15 bits. Nas 70 tramas dos vetores atuais, 42 são curtos e 28 longos. Ele varia por comando nos dados capturados, mas não foi estabelecida sua função elétrica/lógica (por exemplo, se é marcador, parte de outra codificação ou compensação). Por isso, os firmwares raw preservam esse pulso em vez de recalculá-lo. O intervalo de separação também varia; não se deve substituir os valores capturados por uma pausa única sem testar.

## 4. DIP: representação e cobertura das capturas

O endereço DIP tem quatro bits, portanto existem 16 combinações, de `0000` a `1111`. A representação binária precisa preservar zeros à esquerda: `0001` é o valor decimal 1 e `1000` é o valor decimal 8.

As capturas raw consolidadas cobrem cinco dos 16 endereços:

| DIP binário | Decimal | Combinações capturadas | Comandos capturados nesse DIP |
|---|---:|---:|---|
| `0000` | 0 | 4 | velocidade 3, lâmpada, timer 2 h, velocidade 2 |
| `0001` | 1 | 19 | todos os 19 comandos |
| `0101` | 5 | 4 | velocidade 1, velocidade 3, lâmpada, timer 1 h |
| `1010` | 10 | 4 | velocidade 1, lâmpada, timer 1 h, desliga vento |
| `1111` | 15 | 4 | velocidade 1, lâmpada, liga/desliga ventilador, timer 1 h |
| **Total** | — | **35** | — |

Não há capturas raw completas de todos os 16 endereços. Em especial, 11 endereços não aparecem nos vetores de referência. A possibilidade de montar qualquer endereço a partir do padrão binário observado é uma conclusão do protocolo e da composição dos bits, mas ainda precisa de validação física nos endereços sem captura direta.

## 5. Tabela dos 19 comandos

O número decimal é o valor dos sete bits finais do quadro. A coluna “pulso extra” resume o que está nas capturas raw em DIP `0001`; ela não atribui uma função ao pulso.

| Botão | Comando decimal | Bits do comando | Pulso extra medido | Conversa de captura DIP `0001` |
|---|---:|---:|---|---|
| Velocidade 3 | 0 | `0000000` | longo | Configurar Decodificador RF (13) |
| Velocidade 1 | 1 | `0000001` | curto | Configurar Decodificador RF (13) |
| Liga/desliga lâmpada | 2 | `0000010` | curto | Configurar Decodificador RF (13) |
| Velocidade 5 | 3 | `0000011` | curto | Configurar Decodificador RF (4) |
| Liga/desliga ventilador | 6 | `0000110` | curto | Configurar Decodificador RF (12) |
| Velocidade 4 | 7 | `0000111` | curto | Configurar Decodificador RF (13) |
| Timer 2 h | 8 | `0001000` | longo | Configurar Decodificador RF (15) |
| Timer 4 h | 17 | `0010001` | curto | Configurar Decodificador RF (15) |
| Timer 6 h | 34 | `0100010` | curto | Configurar Decodificador RF (14) |
| Timer 8 h | 50 | `0110010` | curto | Configurar Decodificador RF (15) |
| Timer OFF | 68 | `1000100` | curto | Configurar Decodificador RF (14) |
| Dormir / ZZZ | 80 | `1010000` | longo | Configurar Decodificador RF (17) |
| Reversão / exaustão de inverno | 81 | `1010001` | curto | Configurar Decodificador RF (16) |
| Timer 1 h | 82 | `1010010` | longo | Configurar Decodificador RF (15) |
| Ventilação de verão | 84 | `1010100` | longo | Configurar Decodificador RF (17) |
| Desliga vento | 86 | `1010110` | curto | Configurar Decodificador RF (8) |
| Velocidade 2 | 104 | `1101000` | longo | Configurar Decodificador RF (17) |
| Velocidade 6 | 112 | `1110000` | longo | Configurar Decodificador RF (8) |
| Brisa | 113 | `1110001` | curto | Configurar Decodificador RF (16) |

“Lâmpada” e “ventilador” são os comandos observados nos respectivos botões de alternância. As capturas disponíveis não mostram comandos separados para ligar e desligar cada um.

### Comparações de DIP que sustentam a separação

Nos endereços testados, o campo de quatro bits muda conforme o DIP e os sete bits finais permanecem iguais para o mesmo botão. Por exemplo, o comando de velocidade 1 aparece com DIP `0001`, `0101`, `1010` e `1111`, sempre com comando `0000001`. Isso sustenta a separação lógica entre endereço DIP e comando. A cobertura de combinações ainda é parcial fora de `0001`.

## 6. Interferência, perdas e qualidade dos dados

Em ambiente urbano, o usuário relatou recepção quase contínua e sinais de outros itens/vizinhos. Também houve mensagens como `ERRO: BUFFER OVERFLOW`, `Transmissão descartada` e saída em fragmentos. Um exemplo colado continha 45 intervalos, zero separadores detectados, zero quadros encontrados e um fragmento descartado. Esse fragmento não serve como quadro válido para extrair um comando.

As sequências mais úteis são as que contêm quadros completos, repetidos e com separadores coerentes. O histórico compara resultados mais limpos obtidos na casa de campo com o ambiente mais carregado do apartamento. A origem de cada pico não pode ser determinada apenas pela duração dos pulsos.

Para consolidar um código, a evidência mais forte foi a repetição do mesmo payload em vários quadros e a correspondência do campo DIP/comando. Capturas com estouro, menos de um quadro completo ou comandos sem identificação clara foram tratadas como inconclusivas, não como novos códigos.

## 7. Firmware e estado atual dos arquivos

### `firmware_arno_raw.yaml`

Versão de sequências literais capturadas. Contém 35 combinações botão/DIP, cada uma com 96 intervalos (dois quadros e pausas conforme a captura). O DIP é um campo numérico decimal de 0 a 15. A transmissão só é permitida para combinações cadastradas; uma combinação sem captura é cancelada. É a referência mais direta para comparar reprodução de sinais efetivamente medidos.

### `firmware_arno_dip0001.yaml`

Versão fixa em DIP `0001`, com os 19 comandos e vetores raw capturados. Preserva os dois quadros, o pulso extra e os intervalos. O usuário informou que esta versão funcionou. Ela é a linha de base funcional conhecida.

### `firmware_arno_dip_binario.yaml`

Versão criada para permitir digitar o DIP como texto binário. O campo inicia em `0001`, limita o comprimento a quatro caracteres, preserva o valor após reinicialização e o código bloqueia a transmissão se houver qualquer caractere diferente de `0` ou `1`.

A montagem combina o preâmbulo e o prefixo fixo `1110`, pares raw de bit `0` ou `1` para o endereço digitado e o trecho raw de comando de cada um dos 19 botões. O cabeçalho de referência vem de uma captura de velocidade 1 em DIP `0001`; portanto, os cabeçalhos dos outros 15 endereços não são 15 vetores capturados separadamente. Essa composição segue a estrutura observada, mas a versão binária precisa ser compilada e testada antes de ser considerada validada no hardware.

Nenhum firmware foi enviado ao dispositivo como parte desta documentação. As credenciais permanecem referenciadas por `!secret` nos YAMLs e devem continuar fora de documentos compartilhados.

## 8. Correções e conclusões que substituem hipóteses iniciais

- A análise atual separa o preâmbulo de 8 pares dos 15 bits de dados. Uma hipótese inicial de 16 bits não deve ser usada para gerar o endereço/comando.
- Totais raw de 48, 96, 144 ou 432 intervalos correspondem a um ou mais quadros concatenados (em geral, repetição enquanto o botão é pressionado), não a comandos necessariamente diferentes.
- O valor “Timer OFF” usado na tabela consolidada é decimal **68** (`1000100`), conforme as capturas raw do DIP `0001`.
- O pulso extra curto/longo varia; não deve ser inferido apenas pela descrição do botão nem confundido com o último bit do comando.
- A saída com overflow/fragmento não é evidência suficiente para afirmar que o controle enviou um código novo.
- Os valores `EE10E` e semelhantes aparecem em análises iniciais, mas não são a representação usada nesta tabela. Para evitar formatos concorrentes, esta documentação usa os 15 bits observados (`1110 + DIP + comando`) e o número decimal de sete bits do comando, ambos verificáveis nos vetores raw.

## 9. Próximas verificações recomendadas

1. Compilar `firmware_arno_dip_binario.yaml` no ESPHome Builder, usando a configuração de secrets já existente.
2. Testar primeiro com DIP `0001` e comparar alguns botões com a versão fixa que já funcionou. Isso valida se a recomposição do cabeçalho preserva a recepção.
3. Testar um DIP com capturas completas disponíveis, por exemplo `0000` com lâmpada ou velocidade 3, e `0101` com velocidade 1. Comparar cada comando transmitido com o controle físico e, se possível, com uma captura nova.
4. Só depois testar endereços sem captura direta. Anotar DIP, botão, equipamento transmissor, número de quadros e resultado observado.
5. Investigar separadamente o significado do pulso extra e a variação das pausas, sem alterar os vetores de referência até haver comparação controlada.
6. Se a recepção no apartamento continuar contínua, fazer as validações em um momento/ambiente mais limpo ou capturar apenas eventos isolados; não usar fragmentos com overflow para atualizar o mapa de comandos.

## 10. Rastreabilidade

A consolidação usa a série de conversas **“Configurar Decodificador RF”** e **“Configurar Decodificador RF (1)” a “(21)”**, em especial os chats citados na tabela de comandos, e os YAMLs `firmware_arno_raw.yaml` e `firmware_arno_dip0001.yaml`. O arquivo `firmware_arno_dip_binario.yaml` documenta a proposta variável derivada dessas capturas. A pasta `sources/` não continha arquivos de referência nesta cópia do projeto; nenhum item dela foi alterado.
