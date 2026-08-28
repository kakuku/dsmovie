# NVR e câmeras Hikvision

## A rede interna das portas PoE do NVR — a pegadinha número um

NVRs Hikvision com portas PoE integradas não colocam essas câmeras na LAN. Cada porta pertence
a uma **rede interna isolada**, tipicamente `192.168.254.x`, com o NVR em `192.168.254.1` e as
câmeras recebendo `.2`, `.3`, e assim por diante.

Consequências que explicam a maioria dos casos "não funciona no Digifort":

- O servidor Digifort, na LAN, **não tem rota** para `192.168.254.x`. A câmera é invisível para
  ele por projeto, não por defeito.
- Com o plug-and-play ativo, o NVR **reescreve o IP da câmera** e **empurra a senha do NVR**
  para ela. Uma câmera que funcionava com senha própria passa a responder só com a senha do
  gravador — e o Digifort, guardando a antiga, passa a receber erro de autenticação.
- O SADP rodando na LAN não encontra a câmera, porque ela não está mais lá.

**Para que NVR e Digifort vejam a mesma câmera**, escolha uma destas:

1. Tirar a câmera da porta PoE do NVR e ligá-la num switch PoE da LAN, com IP da LAN; depois
   adicionar a câmera ao NVR em modo **Manual**, apontando o IP da LAN.
2. Manter na porta PoE, mas mudar a alocação daquela porta de *Plug-and-Play* para **Manual**
   em `Configuration → Camera → Camera` (o caminho varia com a versão do firmware) e endereçar
   a câmera na LAN.

A opção 1 é a mais previsível e a que eu recomendaria por padrão em instalação que precisa dos
dois consumidores.

## Ativação e SADP

Câmeras Hikvision saem de fábrica **inativas** — sem senha definida. O SADP mostra o status:

- `Inactive` — precisa ser ativada (definir senha) antes de qualquer outra coisa. Enquanto
  inativa, ela responde ao SADP e a mais nada.
- `Active` — normal.

O SADP também permite corrigir IP, máscara e gateway sem acessar a interface web, o que
resolve o caso da câmera com IP de outra sub-rede. Rode-o sempre na mesma rede física da
câmera; ele trabalha por broadcast e não atravessa roteador.

**Bloqueio por tentativas** (`illegal login` / "usuário bloqueado"): após várias senhas
erradas a câmera bloqueia o acesso por um período (na faixa de 30 minutos). O sintoma engana,
porque parece senha errada mesmo depois de acertá-la. Se houver suspeita, espere o tempo ou
reinicie a câmera antes de concluir qualquer coisa sobre credencial.

**Reset de fábrica:** botão físico interno (segurar durante o boot, ~10 s) ou pela web em
`Configuration → System → Maintenance → Default`. O reset físico é o que vale como teste
definitivo antes de condenar o hardware — o reset pela web pode preservar a rede.

## Usuário ONVIF é separado

Este é um erro silencioso e muito comum. Na Hikvision, o ONVIF tem base de usuários própria e
vem desabilitado em boa parte dos firmwares. O usuário `admin` da interface web **não é**
automaticamente um usuário ONVIF.

Caminho: `Configuration → Network → Advanced Settings → Integration Protocol` — habilitar
ONVIF e **adicionar um usuário ONVIF** ali. Use esse usuário no Digifort quando a integração
for por ONVIF.

Sintoma correspondente: a câmera abre na web normalmente, o RTSP funciona no VLC, e mesmo
assim o Digifort via ONVIF devolve falha de autenticação.

## Relógio e autenticação ONVIF

A autenticação ONVIF (WS-Security) assina as requisições com timestamp. Divergência de poucos
minutos entre o relógio da câmera e o do servidor faz a autenticação ser recusada, com
mensagem que parece credencial inválida.

Confira em `Configuration → System → System Settings → Time Settings`: fuso horário correto e,
de preferência, NTP apontando para o mesmo servidor que o Digifort usa. Vale checar sempre que
a câmera voltou de um reset ou ficou muito tempo sem energia.

## Portas

| Porta | Serviço | Observação |
|---|---|---|
| 80 | HTTP / web / ONVIF / ISAPI | pode estar remapeada se houver NAT |
| 443 | HTTPS | |
| 554 | RTSP | streaming |
| 8000 | SDK / porta de serviço | é a porta usada pelo driver nativo Hikvision em VMS |

Em `Configuration → Network → Basic Settings → Port` dá para conferir e alterar. Quando a
câmera está atrás de NAT, cada uma dessas portas precisa do seu redirecionamento — e o VMS
precisa ser configurado com as portas externas.

## URLs RTSP

```
Principal:   rtsp://usuario:senha@IP:554/Streaming/Channels/101
Secundário:  rtsp://usuario:senha@IP:554/Streaming/Channels/102
```

O padrão do número do canal é `<canal><stream>`: canal 1, stream 1 = `101`. Num NVR, o canal
muda: a câmera do canal 3 é `301`.

## ISAPI

A API HTTP da Hikvision responde direto no navegador e serve como teste rápido de que os
serviços estão de pé, autenticando com o usuário da câmera:

```
http://IP/ISAPI/System/deviceInfo        modelo, firmware, número de série
http://IP/ISAPI/System/status            uptime e estado
```

Se o `deviceInfo` responde XML, a câmera está sadia na camada de serviços e o problema é do
consumidor.

## Codec

Firmwares recentes entregam H.265 por padrão. Versões antigas de VMS e alguns NVRs de outra
marca só tratam H.264, e o resultado é conexão que estabelece sem imagem. Em
`Configuration → Video/Audio` mude o *Video Encoding* do stream principal para **H.264** como
teste — se a imagem aparece, a causa está confirmada e a decisão passa a ser atualizar o VMS
ou manter H.264.

## Firmware

Firmwares muito antigos na câmera ou versões antigas de VMS podem simplesmente não se
entender. Antes de atualizar, registre a versão atual (`ISAPI/System/deviceInfo` ou a tela de
manutenção) — e atualize com a câmera acessível de perto, porque um firmware errado pode
deixá-la inacessível pela rede.
