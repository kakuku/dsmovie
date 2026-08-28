# Fibra óptica e conversor de mídia no caminho

Topologia comum quando a dome está em poste, perímetro, portaria ou prédio vizinho. Ela muda o
diagnóstico de forma substancial — e a parte mais útil é o que ela **elimina**.

---

## O que a presença de fibra elimina de imediato

Diga isso à pessoa logo, porque poupa etapas inteiras:

- **Conversor de mídia comum não transporta PoE.** Se o enlace óptico está entre o switch e a
  câmera, a energia PoE do switch nunca chega à dome — ela é alimentada localmente. Toda a
  investigação de classe PoE e de budget do switch deixa de valer para essa câmera. A suspeita de
  energia não some, **muda de endereço**: passa a ser a fonte local que alimenta o conversor e a
  dome, frequentemente a mesma para os dois.
- **Conversor é camada 1, transparente ao endereçamento.** Não altera IP, máscara nem VLAN.
  Hipóteses de conflito de endereçamento caem de prioridade, salvo se houver um switch gerenciado
  junto ao conversor.

Em compensação, o enlace vira o **ponto único de falha compartilhado** entre a câmera e todos os
consumidores — exatamente o que o princípio de contagem do `SKILL.md` procura. Uma dome que falha
no VMS e no NVR ao mesmo tempo, com fibra no caminho, tem no enlace o candidato mais forte.

---

## Segmentação: o enlace divide o caminho em três trechos

Esta é a vantagem prática. Em vez de um caminho monolítico, há três segmentos testáveis
isoladamente:

1. **Câmera ↔ conversor A** — cobre curto, no poste
2. **Conversor A ↔ conversor B** — o enlace óptico
3. **Conversor B ↔ switch/NVR** — cobre curto, no rack

**Teste de bypass** (o que mais economiza tempo em todo o atendimento): ligar um notebook com IP
da rede no lugar da câmera, no patch do conversor A.

- **Alcança o servidor do outro lado** → fibra e conversores estão sadios; a suspeita volta para a
  câmera e sua alimentação local.
- **Não alcança** → o defeito está no enlace, e a câmera está inocentada sem ninguém abrir a caixa
  dela nem subir no poste.

---

## Ler os LEDs — e por que o LED do switch mente

Peça a leitura dos LEDs **das duas pontas, lado a lado**. Um conversor típico tem indicação de
energia (PWR), link de cobre (TX/Link/100/1000) e link óptico (FX ou LOS).

| Leitura | Significado |
|---|---|
| Tudo aceso nas duas pontas | Enlace fisicamente de pé — mas isso não garante qualidade; ver atenuação |
| FX apagado em uma ponta só | Fibra rompida naquele sentido, conector solto, ou **TX/RX invertidos** |
| FX apagado nas duas | Rompimento no lance, ou conversor morto |
| PWR apagado | Fonte local. Se ela também alimenta a dome, explica o caso inteiro |

**A armadilha:** conversores sem **Link Fault Pass-Through** (LFP, também chamado FEF — Far End
Fault) não propagam a queda do lado óptico para o lado de cobre. O switch continua mostrando link
ativo mesmo com a fibra rompida. O LED verde na porta do rack então não é evidência de nada, e é
o que faz o técnico procurar o problema em todo lugar errado. Trate a leitura das duas pontas do
conversor como a única evidência válida de estado do enlace.

---

## Orçamento de distância: a causa que passa despercebida

O alcance do multimodo **encolhe quando a velocidade sobe**. Valores típicos, a confirmar no
datasheet do transceptor:

| Padrão | Fibra | Alcance típico |
|---|---|---|
| 100BASE-FX | Multimodo | ~2 km |
| 1000BASE-SX | Multimodo OM1 (62,5/125) | ~220 m |
| 1000BASE-SX | Multimodo OM2 (50/125) | ~550 m |
| 1000BASE-LX | Monomodo | 5–10 km |
| Conversores monomodo 1310/1550 nm | Monomodo | 20–40 km, conforme o modelo |

Speed dome em poste ou perímetro ultrapassa 220 m com facilidade. Um par de conversores
negociando **1 Gbps num lance multimodo longo demais** produz um enlace que sobe, acende os LEDs
e passa ping — operando no limite da sensibilidade, derrubando pacotes suficientes para matar o
vídeo e não o ping. É uma das explicações mais elegantes para "a câmera responde mas não aparece
imagem em lugar nenhum".

**Teste gratuito:** ler o LED de velocidade (1000/100) nas duas pontas e confrontar com a metragem
real do lance. Se estiver em 1000M acima do orçamento, **forçar 100M nos dois conversores** (DIP
switch ou configuração) costuma estabilizar na hora. 100 Mbps é folgado para uma dome, mesmo
servindo NVR e VMS simultaneamente.

---

## Identificar o que está instalado

**Cor da jaqueta do cordão** — convenção amplamente seguida, mas confirme com a etiqueta quando
houver dúvida:

| Cor | Tipo |
|---|---|
| Laranja | Multimodo OM1 / OM2 |
| Água (aqua) | Multimodo OM3 |
| Água ou violeta | Multimodo OM4 |
| Amarelo | Monomodo |

**Fibra dupla × BiDi (WDM):**

- **Dupla** — dois conectores, TX e RX rotulados separadamente. O TX de uma ponta vai no RX da
  outra; inverter derruba o link. É a falha clássica depois de alguém mexer na caixa.
- **BiDi / WDM** — um conector só, e as pontas **precisam ser complementares** (A/B, ou
  1310/1550 cruzados). Duas unidades iguais nunca estabelecem link. Suspeite forte disso quando
  alguém substituiu um conversor queimado por "outro igual".

Saber qual dos dois é elimina metade das hipóteses de imediato.

---

## Atenuação: a assinatura de "ping passa, vídeo não"

Perda óptica pequena e constante derruba uma fração de pacotes que o ping mal registra e que um
stream H.264/H.265 não tolera. Quando o sintoma é vídeo travado ou ausente com rede aparentemente
boa, investigue nesta ordem — do mais barato ao mais caro:

1. **Contaminação do ferrolho.** É a causa número um de falha em fibra. Uma digital, poeira ou
   gordura basta. Limpar com caneta de limpeza tipo click, ou lenço sem fiapo com álcool
   isopropílico. Limpe também o cordão e o adaptador, não só o equipamento — e recoloque as
   tampas de proteção.
2. **Curvatura abaixo do raio mínimo.** Abraçadeira apertada demais, sobra enrolada em raio
   pequeno, cabo prensado atrás do rack. Perda por macrocurvatura é invisível na inspeção casual.
3. **Emenda ou conector danificado**, água na caixa de emenda, pigtail quebrado.
4. **Medição.** Power meter óptico nas duas pontas, comparando a potência recebida com a
   sensibilidade do transceptor. Sem margem confortável, o enlace vai falhar sob variação de
   temperatura mesmo estando "funcionando" agora.
5. **VFL** (visual fault locator, laser vermelho) para localizar rompimento ou curvatura severa
   em lance curto.

---

## Duplex e negociação no lado de cobre

Muitos conversores baratos são fixos em 100M full-duplex e não negociam corretamente. Duplex
divergente entre as pontas gera volume alto de CRC e colisão — e produz a mesma assinatura:
**ping perfeito, vídeo impossível**.

Confira a velocidade e o duplex negociados nas duas interfaces de cobre e os contadores de erro
na porta do switch. Confira também os DIP switches de força/auto do conversor. A configuração
precisa ser coerente dos dois lados: fixa em ambos, ou automática em ambos.

---

## Alimentação local

Com o PoE do switch fora do caminho, existe uma fonte local no poste — fonte chaveada, injetor
alimentado no local, ou derivação da rede elétrica. Ela frequentemente alimenta **o conversor e a
dome ao mesmo tempo**, e por isso uma única fonte degradada derruba as duas coisas juntas, o que
confunde o diagnóstico.

Meça a tensão sob carga, com a dome girando e o IR aceso. Fonte de conversor é item de desgaste:
pequena, chaveada, dentro de caixa vedada que esquenta. Substituir por uma fonte conhecida é
teste rápido e conclusivo.

---

## Segurança

- **Nunca olhe para a ponta de uma fibra energizada.** A luz do transmissor é invisível e pode
  causar dano permanente à retina. Desligue o conversor antes de inspecionar o ferrolho e não use
  lupa sem filtro.
- **Fragmentos de fibra** são finos o bastante para penetrar a pele sem serem vistos. Descarte em
  recipiente próprio, nunca soprando ou passando a mão na bancada.
- **Não refaça emenda óptica sem ferramenta e treino.** Uma emenda mal feita é pior que o defeito
  original e destrói a evidência. Limpe primeiro — é gratuito e resolve a maioria dos casos — e só
  então acione quem tem fusionadora.
