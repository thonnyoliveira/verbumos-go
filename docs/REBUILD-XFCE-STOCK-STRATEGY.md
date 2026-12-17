# Verbum OS Go — reconstrução sobre componentes consolidados

## Diretriz

Reconstruir o Verbum OS Go sobre Debian 13 Trixie e XFCE padrão, aproveitando componentes maduros, documentados e mantidos pelo Debian e por seus projetos upstream.

Não desenvolver agora shell, compositor, gerenciador de janelas, dock, painel, central de controles ou aplicativos próprios que já tenham alternativas estáveis.

## Base inicial

- Debian 13 Trixie amd64
- XFCE 4.20 fornecido pelo Debian
- Xorg e XFWM4
- LightDM com greeter GTK
- Thunar e aplicativos padrão XFCE
- NetworkManager
- PipeWire/WirePlumber
- Calamares para instalação
- Chromium como navegador inicial, sujeito à validação da imagem

## Identidade Verbum

Aplicar marca e aparência por meio de mecanismos padrão:

- Tema GTK compatível com XFCE e XFWM4
- Tema de ícones consolidado, com identidade Verbum quando possível
- Wallpaper e branding Verbum
- Configuração nativa do XFCE para painel, menu, dock/taskbar e atalhos
- Tema LightDM suportado pelo greeter utilizado
- Plymouth para splash de inicialização

Priorizar temas e plugins empacotados no Debian ou projetos upstream com código aberto, licença clara e manutenção verificável. Evitar CSS improvisado em seletores não confirmados.

## Método de implementação

1. Auditar e remover da nova branch experimentos de shell/sessão que não façam parte da base XFCE escolhida.
2. Construir uma ISO Debian 13 + XFCE funcional sem customizações visuais próprias.
3. Validar Live, instalação Calamares, sessão, hardware, rede, áudio, suspensão e aplicativos.
4. Selecionar componentes visuais consolidados e conferir licenças e compatibilidade.
5. Aplicar identidade Verbum e testar cada mudança na ISO/VM.
6. Só após estabilidade, introduzir recursos exclusivos Verbum em etapas independentes.

## Princípio de estabilidade

Não substituir componente funcional por implementação própria incompleta. Toda mudança deve ter finalidade clara, diferença verificável e validação. Manter a branch anterior como referência até que a nova base seja comprovadamente funcional.

## Relação com Verbum Pro Education

Go poderá servir como base leve do Pro Education, priorizando baixo consumo, estabilidade, facilidade de implantação e manutenção em computadores escolares. Essa reutilização depende da validação da base Go e de uma avaliação posterior das necessidades específicas da edição educacional.
