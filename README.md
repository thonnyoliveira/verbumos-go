# Verbum OS Go — Clean Rebuild

Branch de reconstrução: `rebuild/minimal-xfce-clean`

Objetivo desta fase: recuperar uma base Debian 13 Live funcional, sem interface personalizada, scripts de sessão Verbum, barras experimentais ou recursos adicionais pesados.

## Ambiente inicial
- Debian 13 Trixie amd64 com live-build
- XFCE padrão para desktop e gerenciamento de janelas
- Xorg + LightDM
- Chromium
- Thunar (gerenciador de arquivos)
- NetworkManager, Wi-Fi e Bluetooth
- PipeWire e controles de áudio
- Calamares para instalação

## Critério de revisão
Esta ISO serve para testar a base funcional e decidir quais componentes permanecem. A interface Verbum e personalizações serão retomadas somente após validar o desktop, as janelas, os aplicativos, rede, áudio, Live e instalação.

Não representa ChromiumOS/ChromeOS Flex; continua sendo uma distribuição Debian Live personalizada.
