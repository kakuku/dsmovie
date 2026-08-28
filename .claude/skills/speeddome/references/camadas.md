# Procedimentos por camada

Comandos no padrão Windows, porque o servidor Digifort e a estação do técnico quase sempre são
Windows. Onde houver diferença, o equivalente Linux vem ao lado.

---

## Camada 1 — Alimentação e física

O teste mais informativo é o **self-test**: ao energizar, uma speed dome sadia gira pan/tilt
até os limites e recolhe. Peça para a pessoa desligar e religar a alimentação e observar.

| Observação | Leitura |
|---|---|
| Faz o self-test completo | Alimentação e placa principal provavelmente ok |
| Nem se mexe, nenhum LED | Sem energia — cabo, injetor, fonte, porta PoE |
| Começa a girar e reinicia no meio | **Energia insuficiente** — o motor puxa corrente e derruba a fonte |
| Gira mas não dá link de rede | Alimentação ok, problema na porta/cabo de dados |

Perguntas que decidem o caso:

- Qual o padrão da porta que alimenta? 802.3af (~15 W), 802.3at/PoE+ (~30 W) ou 802.3bt/Hi-PoE
  (60 W+)? Speed dome com motor e IR frequentemente precisa de at ou bt. Confira o consumo no
  datasheet do modelo e compare com o que a porta entrega.
- Quantas câmeras estão no mesmo switch PoE? O **budget total** do switch pode estourar mesmo
  com cada porta dentro do limite — sintoma típico é a câmera mais distante cair primeiro.
- Comprimento do cabo. Acima de ~100 m o PoE perde tensão e o link degrada. Emenda, conector
  sem capa, umidade em caixa de passagem contam como cabo ruim.

**Teste decisivo de energia:** alimentar a dome por fonte externa dedicada (12 V ou 24 V,
conforme o modelo) em vez de PoE. Se estabiliza, o problema é entrega de energia, não a câmera.

---

## Camada 2 — Rede

```cmd
ipconfig /all                       :: confirma IP, máscara e gateway da estação
ping 192.168.1.64 -t                :: ping contínuo; Ctrl+C encerra
arp -a                              :: MAC aprendido? IP duplicado aparece aqui
tracert 192.168.1.64                :: onde o caminho para, se houver roteamento
```

Linux/macOS: `ip a`, `ping IP`, `arp -n`, `traceroute IP`.

Como ler o ping:

| Resultado | Leitura |
|---|---|
| Respostas estáveis, latência baixa | Camada 2/3 ok — suba para portas |
| "Host de destino inacessível" | Sem rota — sub-rede/VLAN/gateway errado |
| "Esgotado o tempo limite" | IP errado, câmera fora, ou firewall no caminho |
| Responde e perde pacotes em ciclos | **Suspeite de energia ou cabo**, não de rede |
| Responde com TTL/latência estranhos | Possível IP duplicado — confira `arp -a` |

**Descoberta independente do IP:** o SADP (Hikvision) ou o software equivalente do fabricante
acham a câmera por broadcast na camada 2, mesmo com IP fora da sub-rede. Se o SADP acha e o
ping não responde, o problema é endereçamento, não a câmera. Rode o SADP na **mesma rede
física** da câmera; ele não atravessa roteador.

**Teste de MTU** (útil quando o ping normal passa mas o vídeo não flui):

```cmd
ping 192.168.1.64 -f -l 1400
```

Se falha com `-l 1400` e passa com valores baixos, há limitação de MTU no caminho (túnel, VPN,
rádio, VLAN com encapsulamento).

---

## Camada 3 — Portas e serviços

Primeiro o teste humano: abrir `http://IP-DA-CÂMERA` no navegador. Se a interface web carrega e
autentica, as camadas 1–3 estão aprovadas de uma vez.

Se não carrega, teste porta a porta (PowerShell):

```powershell
Test-NetConnection 192.168.1.64 -Port 80     # HTTP / web / ONVIF / ISAPI
Test-NetConnection 192.168.1.64 -Port 554    # RTSP
Test-NetConnection 192.168.1.64 -Port 8000   # SDK Hikvision (porta de serviço)
Test-NetConnection 192.168.1.64 -Port 443    # HTTPS
```

`TcpTestSucceeded : True` = porta aberta. Interpretação:

- **Nenhuma porta abre, mas o ping responde** — a câmera está na rede porém os serviços não
  subiram: firmware travado, câmera em boot loop (volte para energia), ou não ativada.
- **80 abre, 554 não** — RTSP desabilitado ou em porta alternativa; confira nas configurações
  de rede da câmera.
- **80 e 554 abrem, 8000 não** — normal em câmeras não-Hikvision; para Hikvision, indica porta
  de serviço alterada.

---

## Camada 4 — Stream cru no VLC

Este degrau vale mais que qualquer teste dentro do VMS, porque tira Digifort e NVR da equação.
No VLC: *Mídia → Abrir Fluxo de Rede*.

| Fabricante | URL RTSP |
|---|---|
| Hikvision | `rtsp://usuario:senha@IP:554/Streaming/Channels/101` (principal) e `/102` (secundário) |
| Dahua / Intelbras | `rtsp://usuario:senha@IP:554/cam/realmonitor?channel=1&subtype=0` |
| Genérico ONVIF | descubra a URL real com o **ONVIF Device Manager** (gratuito) |

Se a senha tiver caracteres especiais (`@`, `:`, `/`), eles quebram a URL — troque por senha
simples para o teste ou codifique em percent-encoding.

Leitura do resultado:

- **Abre e o vídeo flui** — a câmera está inteiramente sadia. O problema é integração
  (camada 5). Isso encerra qualquer discussão sobre trocar a câmera.
- **Pede usuário/senha repetidamente** — credencial errada, usuário sem permissão de stream,
  ou conta bloqueada por tentativas.
- **Conecta e fica preto / travado** — codec (tipicamente H.265 num consumidor que só faz
  H.264), banda insuficiente, ou limite de conexões simultâneas atingido.
- **Não conecta** — volte à camada 3.

**Antes de concluir qualquer coisa neste degrau**, feche as outras conexões: pare o NVR e o
Digifort de puxar a câmera. Várias domes limitam streams simultâneos e o VLC pode estar sendo
recusado só por ser o quarto cliente.

**ONVIF Device Manager** merece um teste próprio quando a integração for por ONVIF: ele lista
os perfis de mídia, mostra a URL do stream e tem aba de PTZ. Se o PTZ funciona nele e não no
Digifort, o problema é do Digifort, não da câmera.

---

## Camada 5 — Integração

Veja `digifort.md` e `hikvision.md`. A regra geral: adicione a câmera com o **driver nativo do
fabricante** quando existir, e use ONVIF como alternativa de diagnóstico — se o nativo falha e
o ONVIF funciona (ou o contrário), isso por si só já aponta a causa.

---

## Camada 6 — PTZ

Só faz sentido com vídeo estável. Se o vídeo está perfeito e o PTZ não responde:

- Confirme que o movimento funciona **na interface web da própria câmera**. Se nem lá mexe, é
  a câmera (motor, trava mecânica, firmware) — e não adianta mexer no VMS.
- Se mexe na web e não no VMS: o perfil de mídia usado pode não ter o serviço PTZ associado
  (típico em ONVIF), ou o usuário configurado não tem permissão de PTZ, ou o driver escolhido
  no VMS é de um modelo próximo sem suporte ao mesmo protocolo.
- Em dome analógica sobre encoder, confira protocolo (Pelco-D/Pelco-P), baud rate e endereço
  nas dip switches — esses três têm que bater dos dois lados.
- PTZ que trava por prioridade: um usuário com nível mais alto ou uma ronda/preset automático
  em execução pode estar segurando o controle.
