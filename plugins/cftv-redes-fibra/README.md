# cftv-redes-fibra

Plugin do Claude Code para atendimento presencial de campo em CFTV IP, redes e fibra óptica.

Empacota a skill `cftv-redes-fibra`, que entra em ação automaticamente quando a conversa
menciona câmera, NVR, DVR, VMS, Digifort, Hikvision, Dahua, Vivotek, PoE, switch, VLAN,
rádio, airMAX, fibra, OTDR, gravação, PTZ ou Speed Dome — inclusive quando o pedido chega
como relato solto de cliente ("as câmeras não aparecem", "o link tá oscilando").

## O que a skill cobre

- **Diagnóstico por sintoma:** câmera offline, queda intermitente, loop de switch, falha de
  gravação em Digifort e NVR Hikvision/Dahua, imagem degradada, IR e visão noturna,
  PTZ e Speed Dome que não gira.
- **Dimensionamento:** orçamento de potência PoE, banda por resolução e codec,
  armazenamento em GB/dia, orçamento óptico do lance.
- **Fibra óptica:** leitura de traço OTDR, índice de refração, bobina de lançamento,
  eventos reflexivos × não reflexivos, compatibilidade de transceptor.
- **Enlace airMAX:** sinal, piso de ruído, SNR, zona de Fresnel, saturação do receptor.
- **Mudança estrutural:** migração de sub-rede sem acesso remoto, segmentação em VLAN,
  priorização de tráfego.
- **Encerramento:** checklist de aceite, laudo de link óptico, as-built, relatório de
  atendimento.

Premissa central da skill: **tudo fecha presencialmente.** Nenhuma recomendação depende de
VPN, DDNS, P2P, nuvem ou "configura depois remotamente" — o que não for validado dentro da
janela de atendimento volta como novo chamado.

## Instalação

```
/plugin marketplace add kakuku/dsmovie
/plugin install cftv-redes-fibra@cftv-marketplace
```

Ou pela linha de comando:

```
claude plugin marketplace add kakuku/dsmovie
claude plugin install cftv-redes-fibra@cftv-marketplace
```

O plugin carrega na próxima sessão do Claude Code.

## Estrutura

```
plugins/cftv-redes-fibra/
├── .claude-plugin/
│   └── plugin.json                     manifesto do plugin
├── skills/
│   └── cftv-redes-fibra/
│       └── SKILL.md                    a skill
└── README.md
```

O manifesto do marketplace fica na raiz do repositório, em `.claude-plugin/marketplace.json`.

## Manutenção

- Ao editar a skill, suba a `version` **nos dois** manifestos — `plugin.json` e a entrada
  correspondente em `marketplace.json`. Se divergirem, o `claude plugin tag` reclama.
- Valide antes de publicar: `claude plugin validate ./plugins/cftv-redes-fibra` e
  `claude plugin validate .` na raiz.
- Atualize uma instalação existente com `claude plugin update cftv-redes-fibra`.

## Custo de contexto

Medido com `claude plugin details cftv-redes-fibra`:

| | tokens |
|---|---|
| Sempre ativo (descrição, em toda sessão) | ~410 |
| Ao acionar a skill | ~5,7k |
