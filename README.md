# Verbum OS Go

Branch de trabalho: `rebuild/minimal-xfce-clean`

Verbum OS Go é um sistema leve baseado em Debian/Linux, com foco em experiência web, identidade visual própria e privacidade. A base atual utiliza componentes maduros do Debian e XFCE para preservar compatibilidade e estabilidade.

## Base do sistema

- Debian 13 Trixie amd64 com live-build
- XFCE para desktop e gerenciamento de janelas
- Xorg + LightDM
- Chromium
- Thunar
- NetworkManager, Wi-Fi e Bluetooth
- PipeWire e controles de áudio
- Calamares para instalação

## Estratégia de desenvolvimento

### Fase 1 — Aparência e identidade visual

Personalizar somente a camada visual do sistema original:

- Tema Verbum Light, com tons azul-gelo, azul-celeste e lavanda
- Ícones e identidade visual Verbum
- Papel de parede oficial com a coruja Verbum
- Aparência do desktop, painéis, menu e dock
- Fontes, cores, transparências e detalhes visuais compatíveis com XFCE

Nesta fase, não desenvolver nem substituir funcionalidades internas do sistema.

### Fase 2 — Validação da base original

Validar o sistema com os componentes Debian/XFCE preservados:

- Inicialização e sessão gráfica
- Gerenciamento de janelas
- Aplicativos e Chromium
- Rede, Wi-Fi e Bluetooth
- Áudio
- Ambiente Live e instalação pelo Calamares

### Fase 3 — Recursos exclusivos Verbum

Somente após a base original estar funcionando de forma estável, desenvolver recursos próprios gradualmente. Cada componente será implementado, testado e consolidado antes de substituir uma solução madura existente.

## Regra de estabilidade

Primeiro personalizar a aparência; depois validar o sistema original; somente então desenvolver e substituir funcionalidades. Não comprometer componentes essenciais nem trocar recursos funcionais por implementações incompletas.

## Posicionamento

Verbum OS Go é uma distribuição Debian personalizada com experiência web-first e identidade própria. É inspirado na proposta de sistemas como ChromeOS Flex, mas não é baseado no ChromiumOS nem constitui uma versão oficial do ChromeOS.
