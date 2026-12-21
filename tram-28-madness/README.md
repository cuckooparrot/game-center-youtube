# Tram 28 Madness — pacote web para o Shu

Miyao-Andrade · 21 de dezembro de 2026

Jogo web autónomo: conduzir o elétrico 28 de Lisboa com campainha, travão,
acelerador e mudança de via só nas bifurcações. 10 níveis
(Martim Moniz → Campo de Ourique), eventos, bónus, 9 versões do elétrico,
modo infinito, sons sintetizados, PT/EN.

## Conteúdo

- `index.html` — o jogo completo num só ficheiro (Three.js incluído,
  sem CDN nem chamadas externas).

## Como alojar

Opção recomendada (ver plano de alojamento): servir em
`games.miyao-andrade.org/tram-28-madness/`, ao lado de `/chicken-chaos/`
e `/moon-post/`, com HTTPS e cache controlada por versão.

Basta colocar o `index.html` nessa pasta. Também funciona em qualquer
pasta estática ou incorporado por iframe noutra página, mas a página
própria é preferível para ecrã inteiro no telemóvel.

## Avisos importantes

- **Save preso ao domínio**: o progresso (níveis, estrelas, garagem,
  recorde infinito) fica no `localStorage` do browser, ligado à origem
  (esquema + domínio). Escolher o endereço definitivo antes de divulgar;
  mudar de domínio/subdomínio depois faz o progresso "desaparecer"
  (fica guardado no endereço antigo). Um redirecionamento não transporta
  o save.
- **Nada publicado sem aprovação da Patty**: build, endereço, textos e
  materiais precisam do OK dela antes de ir para o ar ou para o
  formulário do YouTube Playables.
- **Performance**: é um jogo 3D; testar em telemóvel fraco (FPS e tempo
  até interagir) antes de divulgar. Qualidade adaptativa já incluída.
- **IP**: sem marcas/logótipos da Carris; sons 100% sintetizados, sem
  amostras de vídeos.
- Atualizar a build no mesmo endereço mantém o save dos jogadores.

## Plano completo

Ver `tram-28-madness-plano-alojamento-playables.md` (fases, testes
fechados, formulário Playables, SDK/IARC se houver convite).
