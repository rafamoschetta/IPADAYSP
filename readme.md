# IPA Day SP — Design System

Sistema de identidade visual do **IPA Day São Paulo**, um festival de cervejas artesanais (IPA) com música ao vivo e comida de rua. Edição: **8 de Agosto · Tendal da Lapa · São Paulo**.

Este design system foi derivado das peças reais de comunicação do Instagram do evento, do logotipo oficial e do Key Visual (KV) 2025.

---

## A marca em uma frase
Cerveja, música e lúpulo numa estética **urbana, crua e irreverente** — graffiti, pincelada de tinta, parede raspada e neon de balada. Punk de rua encontra festival craft.

## Fontes deste design system
- `assets/logo-ipaday-sp.png` — logotipo oficial (graffiti rosa + São Paulo cyan + lúpulo).
- `assets/kv-principal.jpg` — Key Visual 2025 (parede de graffiti, CERVEJA/MÚSICA/LÚPULO).
- `assets/poster-*.jpg` — 6 peças reais do feed, que definem os dois modos visuais.

---

## OS DOIS MODOS VISUAIS

A marca opera em **dois registros** que compartilham a mesma paleta e energia:

### 1. PUNK / GRUNGE POSTER (modo dominante do feed)
Fundo preto raspado e arranhado · headline em **pincelada seca** branca e vermelha · marcas desenhadas à mão (coroa, estrela, X, caveira morta, setas, sublinhados) · recortes de foto com bordas rasgadas · caixas de destaque (fita vermelha, swipe amarelo).
> Ex.: "VAGAS ABERTAS", "O QUE VOCÊ QUER COMER NO IPA DAY?", "TRAGA ELA PARA ESTE PALCO", "TALENTOS DAS RUAS", "PROCURA-SE MARCAS COM ALMA".

### 2. FESTIVAL / NEON (logo + KV + promo de ingresso)
Fundo preto · cores neon saturadas (rosa, ciano, amarelo, roxo) · graffiti tags, drips e splatters · setas e raios spray · brilho neon. Usado no logo, KV e nas peças de venda de ingresso.
> Ex.: KV "CERVEJA / MÚSICA / LÚPULO", poster "TODO MUNDO TEM UM MOTIVO PRA IR — R$ 69,90".

**Regra de ouro:** fundo é SEMPRE escuro. Nunca fundo branco/claro.

---

## CONTENT FUNDAMENTALS (tom de voz e copy)

- **Idioma:** Português do Brasil, registro coloquial de rua.
- **Pessoa:** fala direto com "você" — provocativo, convida à ação ("TRAGA ELA", "VEM PRA CÁ").
- **Caixa:** headlines majoritariamente em CAIXA ALTA. Notas e legendas em manuscrito misturam caixa.
- **Densidade:** uma palavra vale por uma frase. Headlines quebram em 2–4 linhas curtas, cada linha numa cor/peso diferente.
- **Pontuação:** exclamação e interrogação são parte do visual ("ALMA!", "IPA DAY?"). Pontos finais decorativos no logo ("SÃO PAULO.").
- **Hierarquia de mensagem:** pergunta/gancho → resposta/produto → CTA + dados (data, local, preço).
- **Palavras-chave da marca:** CRU · AUTÊNTICO · SEM FRESCURA · DIRETO · IRREVERENTE · VIVO.
- **Emoji:** evitar como decoração. Ícones desenhados (📅 📍 ⚡) aparecem apenas como pictogramas pintados, nunca emoji do sistema.
- **NÃO É:** corporativo, polido, explicativo, prolixo, neutro.

Exemplos reais de copy:
- "PROCURAMOS AS MELHORES IPAs DO BRASIL!"
- "BOA COMIDA, CERVEJA & AMIGOS"
- "FESTIVAL COM ENTRADA DE APENAS R$ 69,90"
- "TODO MUNDO TEM UM MOTIVO PRA IR!"

---

## VISUAL FOUNDATIONS

**Cores.** Base preta (`--ink-800` #131313) + bone quente (`--bone-100` #F2EEE8). Cinco pops: rosa magenta (#ED1A6E, cor #1 e do logo), ciano (#2ECBE6, "cerveja"), amarelo (#F2D413, "música"), roxo (#A24FD6, "lúpulo/palco") e vermelho punk (#D8201F, urgência/brush). No modo grunge predomina **bone+vermelho**; no modo festival, **rosa+ciano+amarelo**. Cada pilar tem sua cor.

**Tipografia.** Quatro vozes: *Bangers* (graffiti/logo), *Permanent Marker* (pincelada — alma do poster; substituto livre da brush pintada à mão do original), *Anton* (caps pesado de impacto), *Barlow Condensed* (apoio/corpo). Headlines enormes, nunca tímidas.

**Fundos.** Sempre escuros e texturizados: parede de concreto/graffiti, papel raspado, arranhões. Use `.bg-concrete`, `.tex-grain`, `.tex-vignette`. Splatters e drips de tinta espalhados. Nunca gradiente liso sem textura.

**Imagens.** Fotos com forte contraste — P&B granulado (modo grunge) ou cor saturada com luz de palco (modo festival). Recortes com contorno colorido (stroke rosa/roxo) e borda rasgada. Comida e cerveja em close apetitoso.

**Marcas desenhadas (grafismos).** Coroa, estrela de 5 pontas (traço contínuo), X (sozinho ou em fileira), caveira/smiley morto (olhos XX, boca ondulada), setas curvas, raios, sublinhados de pincel, lúpulo, caneca. Sempre com aparência de feitas à mão/spray. Ver seção ICONOGRAPHY.

**Cantos e bordas.** Cru: cantos majoritariamente retos (`--radius-md` 6px no máximo para UI; tags em pill). Bordas blunt (`--bw-bold`/`--bw-chunk`). Destaques com pincelada (`.hl-brush`) ou fita, não com retângulo arredondado limpo.

**Sombras.** Marca é flat. Sombra = ou **glow neon** (festival) ou **offset duro tipo adesivo** (`--offset-rosa`, `--offset-ink`). Evitar soft drop-shadow corporativo.

**Animação.** Energia, não suavidade. Entradas rápidas com leve overshoot/rotação (como adesivo sendo colado), shake/jitter sutil em destaques. Nada de fades longos e elegantes. Respeitar `prefers-reduced-motion`.

**Hover/press.** Hover: cor mais saturada + leve `rotate`/`scale(1.03)`. Press: escurece (`-deep`) e `scale(0.97)` ou afunda o offset shadow.

**Transparência/blur.** Pouco blur. Sobreposições são de tinta opaca, não vidro. Vignette sim, glassmorphism não.

---

## ICONOGRAPHY

A marca NÃO usa um icon-font corporativo. O vocabulário de ícones é **desenhado à mão / spray**, sempre com traço irregular:

- **Coroa** (3 pontas, drips) — rosa/roxo/amarelo. Selo de "o melhor".
- **Estrela 5 pontas** em traço único — vermelho/amarelo. Atitude punk.
- **X** solto ou em fileira (xxx) — bone/vermelho. Textura de canto.
- **Caveira/Smiley morto** — olhos "X X", boca ondulada. Humor irreverente.
- **Setas curvas** de pincel — apontam para CTAs e produtos.
- **Raio, Lúpulo, Caneca de chopp** — pictogramas de pilar.
- **Pictogramas de dado** (calendário, pin de local) — desenhados, preenchidos em rosa/amarelo, nunca emoji do sistema.

Para UI/protótipos onde um ícone limpo é necessário (não decorativo), use **Lucide** via CDN como apoio neutro, mantendo os grafismos pintados para o impacto. Evitar emoji do sistema operacional.

Os grafismos estão recriados como SVG inline nos componentes/cards (`guidelines/grafismos.card.html` e `components/`).

---

## ÍNDICE / MANIFESTO

**Raiz**
- `styles.css` — entry point (só @imports). Consumidores linkam este arquivo.
- `readme.md` — este guia.
- `SKILL.md` — instruções para uso como Agent Skill.

**`tokens/`** — `fonts.css`, `colors.css`, `typography.css`, `spacing.css`, `textures.css`.

**`assets/`** — logo, KV, 6 posters reais do feed.

**`guidelines/`** — specimen cards (cores, tipo, spacing, grafismos, texturas) que populam a aba Design System.

**`components/`** — primitivas React reutilizáveis (Button, Tag, Crown/grafismos, PosterFrame, InfoPill, etc.).

**`templates/`** — peças prontas reutilizáveis: post de feed (1080²), story (1080×1920), poster de line-up. Pontos de partida para novas peças.

---

## CAVEATS / SUBSTITUIÇÕES
- **Fonte brush:** os headlines dos posters originais usam uma **brush seca pintada à mão** (provavelmente licenciada/custom). Usei *Permanent Marker* (Google Fonts) como substituto acessível. Se a marca tiver o arquivo da fonte original, me envie para trocar.
- **Logo:** disponível só em PNG sobre fundo claro. Ideal ter versão vetorial (SVG/AI) e versões mono para usos pequenos.
