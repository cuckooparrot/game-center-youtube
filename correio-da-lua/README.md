# Correio da Lua — Moon Post · pacote para a web

Jogo completo num único ficheiro: `index.html` (cerca de 183 KB, sem dependências externas — sem imagens, fontes ou scripts de fora). Funciona com toque e rato, em português e inglês.

## Opção 1 — Página própria (recomendada)

1. Criar a pasta do jogo no servidor, por exemplo `correio-da-lua/`.
2. Colocar lá dentro o `index.html` deste pacote, sem mudar o nome.
3. O jogo fica jogável em `https://miyao-andrade.org/correio-da-lua/` (ou no subdomínio que escolherem, ex. `moonpost.miyao-andrade.org`).

## Opção 2 — Incorporado noutra página

Com o ficheiro já alojado, colar este código na página onde o jogo deve aparecer e trocar o `src` pelo endereço real:

```html
<div style="max-width:960px;margin:0 auto;">
  <iframe
    src="/correio-da-lua/"
    title="Correio da Lua — Moon Post"
    loading="lazy"
    allowfullscreen
    style="width:100%;height:min(90vh,720px);border:0;border-radius:16px;display:block;background:#0b1026;">
  </iframe>
</div>
```

## Notas importantes

- **Progresso guardado no browser:** nível, moedas, Álbum de Sonhos e selos ficam guardados no browser de cada jogador, ligados ao domínio onde o jogo estiver alojado. Se mudarem de domínio mais tarde, os saves antigos não migram automaticamente — por isso vale a pena escolher já o endereço definitivo.
- **Sem servidor especial:** é HTML estático; qualquer alojamento web serve. Não precisa de base de dados nem de backend.
- **Teste rápido depois de publicar:** abrir no telemóvel e no computador, jogar um nível, fechar e reabrir — deve aparecer "Continuar" no nível onde ficou.
- Nada disto publica o jogo por si só: só fica online quando o ficheiro for colocado no servidor.
