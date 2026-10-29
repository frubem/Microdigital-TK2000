# Fabricação — Microdigital TK2000 (Rev. 3)

**Português** | [English](README.en.md)

Esta pasta reúne os arquivos necessários para **fabricar a placa de circuito impresso** da réplica do TK2000.

Ela é somente o pacote de **fabricação**: os arquivos de entrada para enviar ao fabricante de PCB e a lista de compras de componentes. O projeto completo (esquema, layout, fotos e firmware do PLD) está no repositório raiz.

| Arquivo | O que é |
|---|---|
| `Microdigital-TK2000_Rev3.zip` | Os **Gerbers X2** e os arquivos de furação (Excellon) para fabricação da placa. É este arquivo que se envia à fábrica. |
| `Microdigital-TK2000_Rev3.html` | A **BOM interativa** (Interactive BOM do KiCad). Abrir no navegador para comprar e montar componente por componente. |

Ambos os arquivos são **autocontidos** (funcionam offline) e foram gerados com KiCad 7.0.11 / iBOM v2.12.0 a partir do projeto na revisão 3 (26/10/2026).

---

## 1. O que está dentro do ZIP

Placa **dupla face**, **236,9 × 169,9 mm** (~237 × 170 mm), 1255 pads, **1836 furos metalizados** + 1 não metalizado.

| Arquivo | Camada / Função |
|---|---|
| `TK2000-F_Cu.gtl` | Cobre, face superior (L1) |
| `TK2000-B_Cu.gbl` | Cobre, face inferior (L2) |
| `TK2000-F_Mask.gts` / `TK2000-B_Mask.gbs` | Máscara de solda, topo / verso |
| `TK2000-F_Paste.gtp` / `TK2000-B_Paste.gbp` | Pasta de solda, topo / verso |
| `TK2000-F_Silkscreen.gto` / `TK2000-B_Silkscreen.gbo` | Legenda (serigrafia), topo / verso |
| `TK2000-Edge_Cuts.gm1` | Contorno da placa (perfil de corte) |
| `TK2000-PTH.drl` | Furação metalizada (1836 furos, 11 diâmetros: 0,6 a 3,5 mm) |
| `TK2000-NPTH.drl` | Furação não metalizada (1 furo de 2,7 mm) |
| `TK2000-PTH-drl_map.gbr` / `TK2000-NPTH-drl_map.gbr` | Mapa de furação (só conferência na fábrica, não é para fabricar) |

Para produzir a placa, envie o `.zip` **inteiro** — a maioria das fábricas não consegue reconstituir o conjunto a partir de arquivos soltos.

---

## 2. A BOM interativa (o que você realmente vai usar para montar)

Abra o `Microdigital-TK2000_Rev3.html` no navegador. É um arquivo único, sem internet, com a lista de componentes do lado esquerdo e o **desenho da placa do lado direito**. As duas telas são sincronizadas:

- **Clicar numa linha da tabela** destaca os componentes no desenho da placa (e vice-versa).
- **Clicar num componente no desenho** rola a tabela até a linha correspondente.
- **Caixas de seleção `Sourced` e `Placed`** — uma para "comprado" e outra para "montado". Conforme você vai marcando, o menu mostra o progresso (`X de 206`). O estado fica salvo no navegador, então dá para retomar a montagem depois.
- **Botão `Copy`** copia a tabela inteira para a área de transferência; no menu há **Export/Import** para salvar e recuperar o progresso, e **Save as csv/txt** para gerar a lista de compras.
- **Filtros de visualização** (Tracks, Zones, Pads, Silkscreen, Values, References, Dark mode) ajudam a enxergar o que está embaixo de cada componente.
- **`Ref lookup`** — digite `R23` e ele aponta a posição do componente na placa.

### Resumo da lista

**89 grupos / 206 componentes**. Ficaram fora da lista 4 elementos gráficos (logos) e os capacitores `C51` e `C110` (veja o aviso abaixo).

| Categoria | Qtd. | Observações |
|---|---|---|
| CIs (DIP) | 50 | CPU **6502** (U29), 8 × **4116** (16 KB de RAM), 2 × **2764** (ROM), **GAL16V8** em U41 (aparece como `PAL14L4`, o CI original), 37 × 74LSxx, LM741 |
| Resistores | 54 | Majoritariamente horizontais (`Resistor_P12.7mm_Horizontal`); `R72` é de 220 Ω / **0,5 W** |
| Capacitores | 33 | 24 × 100 nF, 2 × 10 pF, 100 pF, 3 × 100 µF, 47 µF, 10 µF, 1 µF (+ `C51` e `C110`, fora da lista) |
| Diodos / LED | 13 | 2 × zener **12 V** (D69/D71, *remote*), 1 × zener 5V1, 1 × LED, 9 genéricos `D_Small` |
| Transistores | 8 | 4 × BC548, 1 × **BC549** (Q3), 2 × BD140, 1 × BF494B |
| Jumpers de solda | 17 | **6 já vêm fechados (é preciso soldar)**, 11 abertos (opcionais/configuráveis) |
| Conectores | 12 | POWER e **Joystick** (DB-9), MONITOR / AUDIO (RCA), EAR, MIC, controles remotos A/B, alto-falante (AMP), expansão (2×25), P3 (2×08), P5 |
| Cristal / indutores | 3 | Cristal **14,30244 MHz** (Y1), indutores 27 µH (L1) e 2,7 µH (L4) |
| Furos de montagem | 8 | H1–H8 (⌀2,7 e ⌀3,5 mm) |
| Pontos de teste | 8 | TP1, TP3, TP4 (`CAS`), TP6–TP10 |

⚠ **Componentes fora da BOM:** `C51` (82 pF) e `C110` (150 pF) têm lugar na placa, mas estão marcados como *excluídos da BOM* no projeto, por isso não aparecem na lista nem no contador do HTML. Compre-os à parte. O `C110` é o capacitor incluído na Rev. 3 para corrigir os artefatos coloridos em imagens preto e branco.

Os 9 diodos `D_Small` são genéricos: escolha um diodo de sinal que caiba no footprint. Na dúvida, consulte o esquema (`EsquemaKiCad/Microdigital-TK2000_Rev3.pdf`) antes de comprar.

---

## 3. Passo a passo para construir sua réplica

1. **Estude a BOM aberta no navegador.** Antes de gastar dinheiro, entenda o que a placa faz e salve o PDF do esquema da pasta `EsquemaKiCad`.
2. **Peça a placa.** Envie o `Microdigital-TK2000_Rev3.zip` a um fabricante de PCB. As especificações estão todas nos metadados dos arquivos: 2 camadas, ~237 × 170 mm, 1 furo não metalizado de 2,7 mm. Verifique o *preview* da camada cobre antes de aprovar a produção.
3. **Compre os componentes.** Use os botões `Save as csv` / `Copy` da BOM para gerar a lista de compras e acrescente `C51` e `C110`. Componentes TTL ativos (`74LSxx`), 4116, 2764, BD140, o cristal de 14,30244 MHz e a GAL16V8 podem demorar — comece por eles.
4. **Grave o chip customizado.** O U41 era uma `PAL14L4` no TK2000 original; na réplica ela é substituída por uma **GAL16V8** gravada (a BOM ainda mostra o nome `PAL14L4`). O arquivo `TK2000_PAL_GAL16V8.jed` e a equação `TK2000_PAL.pld` (de Victor Trucco) estão no `TK2000_PAL.zip`, na pasta [`PAL`](../PAL) do repositório; grave com um programador de PLD antes de instalar o CI no socket. A placa já liga o pino 19 ao 14 e, com o jumper `J12` fechado, o pino 17 ao 18, como a equação pede.
5. **Monte a placa.** Soldar os componentes verificando a **silk screen** e usando o desenho interativo como referência. Marque `Sourced`/`Placed` no HTML conforme avança — o acompanhamento fica salvo no navegador.
6. **Configure os jumpers.** 6 jumpers precisam ser **soldados (fechados)** de fábrica; os 11 abertos são opções de configuração. Confira no esquema/na BOM o que cada um seleciona.
7. **Valide.** Ligue em uma fonte com limite de corrente e siga os pontos de teste `TP1`–`TP10`. Comece pela alimentação/clock/reset, depois CPU e RAM, e só então vídeo, teclado e áudio. A Rev. 1 foi montada e testada por [hkzlab](https://github.com/hkzlab/TK2000_Build_Notes); as correções da Rev. 3 vieram dessas observações.

### O que mudou na Rev. 3

- Valores de componentes errados ou ausentes foram corrigidos — não há mais valores `"?"` na BOM (`C64`, `R67`, `R72`, `R73` e `R74` agora estão definidos).
- Os diodos de acionamento do *remote* (D69/D71) passaram a ser **zener de 12 V**.
- Corrigido o *feedback* do 741 da entrada de cassete — resistor `R2` (erro herdado do esquema original).
- Incluído o capacitor `C110` para corrigir artefatos coloridos em imagens preto e branco.
- O circuito de saída de vídeo foi alterado para ficar mais próximo do *Apple II+* (novos `R100` e `L4`, Q3 agora é BC549).

### Notas de projeto relevantes

- A parte de **RF foi removida** e substituída por uma **saída de áudio** (`T7 / AUDIO`), usando a ideia publicada por [Victor Trucco](https://www.victortrucco.com/TK/TK2000Som/TK2000Som).
- O jumper que ligava o pino 28 da ROM `U39` ao pino 7 do `74LS244` foi **incorporado ao roteamento**, permitindo o uso de uma ROM **27C128** em vez de 2764.
- A placa foi redesenhada a partir de **fotos** (sem acesso ao original físico), então podem existir diferenças em relação ao TK2000 de fábrica.

---

## Créditos

Recriação da placa: **Clemar Folly Jr.** — <https://x.com/clemarfolly> · <https://www.facebook.com/clemarjr>
Fotos, esquema original e referências: Clube do TK90X, José Ferro, Tabajara Labs e Grupo Microdigital TK 2000 (veja o [README do projeto](../README.md)).
Testes da Rev. 1: [hkzlab](https://github.com/hkzlab/TK2000_Build_Notes).
