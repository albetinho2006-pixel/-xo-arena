# XO ARENA

Jogo do Galo premium, gratuito e preparado para funcionar offline.

## Funcionalidades
- Contra o computador ou dois jogadores no mesmo dispositivo.
- Três dificuldades: Fácil, Médio e Difícil (Minimax).
- Temas claro e escuro.
- Placar, partidas, taxa de vitória e sequência guardados no dispositivo.
- Interface responsiva, ícones SVG e efeitos sonoros gerados localmente.
- PWA com cache offline após a primeira visita.

## Executar
Abra `index.html` num navegador moderno. Para instalar como PWA e ativar o service worker, publique o repositório num endereço HTTPS.

## Publicar com GitHub Pages
O repositório inclui um workflow em `.github/workflows/pages.yml` que valida os ficheiros e publica automaticamente sempre que há alterações na branch `main`.

Configuração inicial necessária:
1. Abra **Settings → Pages** no repositório.
2. Em **Build and deployment → Source**, selecione **GitHub Actions**.
3. Abra o separador **Actions** e confirme a execução de **Deploy XO ARENA to GitHub Pages**.
4. Quando terminar com sucesso, o GitHub apresenta o endereço público em **Settings → Pages**.

## Monetização futura
O projeto está sem anúncios ou compras integrados nesta versão. Antes de monetizar, implementar anúncios com formatos permitidos e respeitar consentimento, políticas da plataforma e experiência do jogador. Não colocar anúncios a cada jogada.

## Estado
Versão inicial 1.0 em evolução. O workflow de publicação está preparado, mas a ativação de GitHub Pages nas definições do repositório e os testes em dispositivos reais ainda estão pendentes.
