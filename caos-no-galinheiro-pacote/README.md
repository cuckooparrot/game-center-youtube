# Caos no Galinheiro · Chicken Chaos — pacote web

Miyao-Andrade · 20 de dezembro de 2026

O jogo inteiro num só ficheiro: `index.html` (cerca de 140 KB, sem dependências
externas, sem chamadas a serviços externos). Funciona em smartphone
(retrato e paisagem) e em browsers desktop, com toque, rato e teclado opcional.

## Forma 1 — Página própria do jogo (recomendada)

Colocar `index.html` no servidor dentro da pasta do jogo, por exemplo:

- `games.miyao-andrade.org/chicken-chaos/` → `chicken-chaos/index.html`

O jogo abre direto nesse endereço, em ecrã inteiro. É esta a forma pensada
no plano de alojamento e Playables
(`caos-no-galinheiro-plano-alojamento-playables.md`).

## Forma 2 — Incorporado noutra página (iframe)

Com o ficheiro alojado, colar na página onde o jogo deve aparecer e trocar
o `src` pelo endereço real:

```html
<div style="max-width:960px;margin:0 auto;">
  <iframe src="/chicken-chaos/" title="Caos no Galinheiro — Chicken Chaos"
    loading="lazy" allowfullscreen
    style="width:100%;aspect-ratio:4/5;max-height:92vh;border:0;border-radius:16px;">
  </iframe>
</div>
```

Notas do iframe: o jogo adapta-se à proporção da caixa; em telemóvel uma
caixa alta (retrato) joga melhor. Se a página tiver altura fixa, garantir
que o iframe não fica cortado em ecrãs pequenos.

## Save — aviso importante

O progresso (pontos, dia, ovos, melhorias, cão e nome, missões, selos,
recorde) guarda-se no browser de cada jogador, **preso ao domínio** onde o
jogo estiver alojado. Se o endereço mudar depois de divulgar, os saves dos
jogadores não migram automaticamente. Escolher o endereço definitivo antes
de partilhar o link.

## itch.io (opcional)

O mesmo `index.html` serve para o itch.io: criar projeto HTML, enviar um ZIP
com `index.html` na raiz, marcar “played in the browser” e embed
fullscreen/mobile friendly. Começar em draft, só passar a público depois de
testar e com aprovação da Patty.

## Antes de publicar

- Testar o link público em telemóvel fora da rede de casa (retrato e paisagem).
- Confirmar que fechar e reabrir mostra CONTINUAR com o progresso.
- Não usar o nome nem assets de Minecraft em nenhuma cópia pública,
  thumbnail ou descrição — pixel art original Miyao-Andrade.
- Nada é publicado nem submetido sem aprovação expressa da Patty.
