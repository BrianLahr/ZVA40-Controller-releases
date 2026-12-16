# ZVA40 Controller: instaladores e atualizações

Programa para Windows que mede parâmetros S (S11 e S21) no analisador de redes vetorial
Rohde & Schwarz ZVA40, com medição contínua, intervalo adaptativo, temperatura lida de um
Arduino, gravação por sessão e visualizador de sessões gravadas.

Este repositório guarda só os **instaladores** e o **canal de atualização automática**
(`latest.json` de cada release). O programa instalado consulta este canal e avisa quando
há uma versão nova.

## Baixar

Página da versão mais recente: **[Releases → Latest](https://github.com/BrianLahr/ZVA40-Controller-releases/releases/latest)**

Baixe o arquivo `ZVA40_Controller_Setup_<versão>.exe` e execute. Se já houver uma versão
instalada (inclusive a 2.0), ela é atualizada no lugar e as configurações são mantidas.

## Requisitos

- Windows 10 ou 11, 64 bits.
- **NI-VISA** para falar com o VNA. Sem ele o programa abre, mas só o simulador funciona.
- Para GPIB com o adaptador **NI GPIB-USB-B**: NI-488.2 **17.6**. As versões 18.x não
  reconhecem mais esse adaptador (erro `VI_ERROR_INTF_NUM_NCONFIG`). Outra saída é
  ligar o ZVA40 por cabo de rede (`TCPIP0::<ip>::inst0::INSTR`).

## Atualizações

Com o programa aberto, ele verifica este canal sozinho (ou pelo botão **Atualizações**).
Ao aceitar, baixa o instalador, confere o SHA-256 informado no `latest.json`, fecha,
atualiza e abre de novo.

---

# ZVA40 Controller: installers and updates (English)

Windows program to measure S-parameters on the Rohde & Schwarz ZVA40 vector network
analyzer. This repository only holds the installers and the auto-update channel.
Download the latest `ZVA40_Controller_Setup_<version>.exe` from
[Releases → Latest](https://github.com/BrianLahr/ZVA40-Controller-releases/releases/latest).
Requires Windows 10/11 64-bit and NI-VISA (NI-488.2 17.6 for the NI GPIB-USB-B adapter).
