# Catálogo indexado por sintoma

Entre por aquilo que a pessoa descreveu. Cada bloco lista as causas na ordem em que compensa
testar — as primeiras são as mais frequentes e as mais baratas de verificar.

---

## "Não funciona em lugar nenhum" (Digifort, NVR e navegador)

Falha simultânea em consumidores independentes elimina configuração de VMS. Investigue o que
é comum a todos.

1. **Sem energia ou energia insuficiente.** Confirme o self-test ao religar. PoE abaixo do que
   o modelo exige é a causa isolada mais frequente em speed dome.
2. **Câmera nunca ativada** (SADP mostra `Inactive`) — responde ao SADP e a mais nada.
3. **IP fora da sub-rede, conflito de IP ou VLAN sem rota.** O SADP acha e o ping não responde?
   É endereçamento.
4. **Cabo/conector/caixa de passagem.** Emenda oxidada, água, distância acima de 100 m.
5. **Firmware travado ou boot loop** — ping responde de forma intermitente, nenhuma porta abre.
6. **Porta do switch com defeito ou desativada.** Trocar de porta é teste de 30 segundos.

---

## "Funciona no NVR mas não no Digifort"

1. **Câmera ligada na porta PoE do NVR Hikvision.** Ela está numa rede interna isolada
   (192.168.254.x) e o servidor Digifort não tem rota até lá. Ver `hikvision.md`.
2. **Senha reescrita pelo plug-and-play do NVR** — a credencial no Digifort ficou velha.
3. **Usuário ONVIF inexistente** na câmera, com o Digifort integrando por ONVIF.
4. **Driver/modelo errado** no cadastro do Digifort, ou porta errada (8000 nativo × 80 ONVIF).
5. **Licença do Digifort esgotada.**
6. **Servidor Digifort em VLAN diferente** da câmera — teste a partir do servidor, não da
   estação do técnico.
7. **Limite de conexões simultâneas** — o NVR já ocupou os slots disponíveis.

---

## "Funciona no Digifort mas não no NVR"

1. **Método de adição errado no NVR** — câmera na LAN exige modo Manual, não plug-and-play.
2. **Canal do NVR já ocupado** ou porta PoE alocada a outro canal.
3. **Codec incompatível** com o NVR (H.265 em gravador antigo).
4. **Limite de canais** do NVR atingido.
5. **Credencial** que o NVR guarda difere da que a câmera realmente tem.

---

## "Conecta mas não aparece imagem" (tela preta, quadro travado)

1. **Codec.** H.265 na câmera com consumidor que só trata H.264. Force H.264 como teste.
2. **Limite de streams simultâneos** atingido — feche VLC e o outro consumidor e repita.
3. **Perfil de mídia** apontando para stream inexistente ou com resolução/FPS fora do aceito.
4. **Multicast** configurado numa rede que não o entrega — teste em unicast.
5. **Banda insuficiente** no caminho (rádio, PLC, uplink saturado) — o stream principal em alta
   resolução não cabe; teste com o secundário.
6. **MTU** limitada no caminho (`ping -f -l 1400` falha).

---

## "Erro de autenticação" / pede senha sem parar

1. **Usuário ONVIF ausente** — na Hikvision ele é separado do usuário web.
2. **Relógio da câmera fora de hora.** A autenticação ONVIF usa timestamp; a mensagem parece
   senha errada, mas a causa é o relógio. Confira antes de trocar senha.
3. **Conta bloqueada** por tentativas erradas (`illegal login`) — espere ou reinicie a câmera.
4. **Senha reescrita** pelo plug-and-play do NVR.
5. **Caractere especial na senha** quebrando a URL RTSP ou a integração.
6. **Usuário sem permissão** de stream/PTZ — teste com administrador para isolar.

---

## "Cai sozinha", "some e volta", "fica offline de madrugada"

Intermitência quase nunca é configuração — configuração errada falha o tempo todo.

1. **PoE subdimensionado.** Cai ao movimentar, ao acender o IR (anoitecer), ou quando o
   aquecedor liga (frio). É o padrão clássico. Teste com fonte externa dedicada.
2. **Budget total do switch PoE** estourado com todas as câmeras ligadas.
3. **Cabo/conector degradado** — perda de pacotes em ciclos no ping contínuo.
4. **IP duplicado** — outro equipamento assumindo o mesmo endereço em parte do tempo.
5. **Sobreaquecimento** da câmera ou do switch.
6. **Reinício programado** configurado na câmera ou no NVR.
7. **Loop de rede / storm** em determinados horários.

Deixe um `ping -t` rodando e peça o horário exato da próxima queda — correlacionar com o que
acontece no local (anoitecer, portão abrindo, compressor ligando) costuma entregar a causa.

---

## "Imagem perfeita, mas o PTZ não mexe"

1. **Testar o movimento na interface web da própria câmera.** Se nem lá mexe, é a câmera —
   motor, trava mecânica ou firmware. Nada no VMS vai resolver.
2. **Modelo aproximado no driver do VMS** — vídeo funciona, comandos de movimento não.
3. **Perfil ONVIF sem serviço PTZ** associado.
4. **Usuário sem permissão de PTZ.**
5. **Prioridade/bloqueio** — outro operador com nível maior, ou ronda/preset automático em
   execução, segurando o controle.
6. **Dome analógica sobre encoder** — protocolo (Pelco-D/P), baud rate e endereço precisam bater
   dos dois lados, incluindo as dip switches.

Teste cruzado que decide: o **ONVIF Device Manager** tem aba de PTZ. Se move por ele e não pelo
Digifort, o problema está no Digifort.

---

## "Parou depois de..." — sempre pergunte o que mudou

| O que mudou | Onde olhar primeiro |
|---|---|
| Troca de switch ou de porta | PoE (padrão e budget), VLAN da porta |
| Atualização de firmware | Codec mudou para H.265; ONVIF desabilitado; usuário ONVIF perdido |
| Troca de senha | Todas as integrações guardam a senha antiga; conta pode estar bloqueada |
| Queda de energia / tempestade | Surto na porta do switch; câmera resetada; relógio zerado |
| Alguém "organizou" a rede | IP duplicado, sub-rede nova, DHCP dando endereço diferente |
| Câmera passou pelo NVR | IP e senha reescritos pelo plug-and-play |
| Obra no local | Cabo rompido, caixa de passagem aberta, umidade |

Um reset de fábrica devolve a câmera a H.265, ONVIF desabilitado, relógio zerado e senha
padrão de uma vez — o que produz vários destes sintomas simultaneamente e confunde o
diagnóstico. Se houve reset, refaça a configuração inteira em vez de caçar sintomas isolados.
