![Fire Emblem: Dragão das Sombras · Tradução PT-BR · Setor 16](docs/img/capa.png)

# Fire Emblem: Dragão das Sombras (PT-BR)

Tradução de **Fire Emblem: Shadow Dragon** (Nintendo DS, Nintendo e Intelligent
Systems, 2008) para o português do Brasil. Feita pelo **Setor 16**.

É a nova versão do primeiro Fire Emblem, de 1990: a história de Marth, o príncipe de
Altea que perdeu o reino para Dolhr e volta do exílio para enfrentar Medeus, o Dragão
das Sombras.

**[Baixar a versão mais recente (Releases)](../../releases/latest)**

> **Aviso:** O jogo ainda não foi zerado do começo ao fim com a tradução nem testado em um DS de verdade. Qualquer bug, é só avisar: [abra uma issue](../../issues).

O pacote traz o patch em BPS, o `LEIAME.txt` com todas as instruções e alguns
prints. Nenhuma ROM é distribuída: você aplica o patch na sua própria ROM americana.

## O que foi traduzido

- Todo o texto do jogo, 2.273 mensagens: prólogo, capítulos, capítulos extras, casas,
  lojas, finais, tutoriais, menus, itens, armas, classes e descrições.
- O texto foi conferido contra o japonês e o inglês, com o roteiro do jogo original de
  Famicom como apoio.
- Gráficos com texto, 503 arquivos: tela-título, menus, títulos de capítulo, faixas de
  turno, combate, "Novo nível!", apresentação das classes, cartões do Guia, conexão,
  Fim de Jogo e Fim.
- A fonte ganhou ã, õ, Ã e Õ, que o jogo não tinha.
- As armas que existem no Fire Emblem Heroes, o único jogo da série com tradução
  oficial em português do Brasil, seguem o nome dele. Os nomes são os mesmos das
  nossas traduções de [A Espada do Selo](https://github.com/setor16ptbr/fire-emblem-a-espada-do-selo-ptbr)
  e [A Espada Ardente](https://github.com/setor16ptbr/fire-emblem-a-espada-ardente-ptbr).
- As classes têm forma feminina: Arqueira, Maga, Paladina, Sábia.

As decisões de tradução estão na seção 5 do [LEIAME.txt](LEIAME.txt).

## Prints

| | | |
|:---:|:---:|:---:|
| ![Tela-título](docs/img/prints/01-titulo.png)<br>Tela-título | ![Diálogo](docs/img/prints/05-dialogo.png)<br>Diálogo | ![Combate](docs/img/prints/12-combate.png)<br>Combate |
| ![Mapa](docs/img/prints/08-mapa.png)<br>Mapa | ![Previsão de combate](docs/img/prints/11-previsao.png)<br>Previsão de combate | ![Turno inimigo](docs/img/prints/10-turno.png)<br>Turno inimigo |
| ![Narração](docs/img/prints/07-narracao.png)<br>Narração | ![Guia](docs/img/prints/13-guia.png)<br>Guia | ![Dificuldade](docs/img/prints/03-dificuldade.png)<br>Dificuldade |

Os 14 prints estão em [docs/img/prints](docs/img/prints).

## Como aplicar

Você precisa da ROM americana **Fire Emblem: Shadow Dragon (USA)**, sem nenhum patch:

| | CRC32 | SHA-1 |
|---|---|---|
| Original (`.nds`, 67.108.864 bytes) | `FED8157C` | `7b7b307ef819ac31a7b71aed2e8e47ff23c1765e` |
| Traduzida v0.9.0 (67.108.864 bytes) | `2BB83869` | `cbfa7116e2ffc48d8905d7aa7a893171c8064b31` |

Aplique o `.bps` com o [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/)
(no navegador) ou o Flips. As ROMs europeia e japonesa **não** servem. O passo a
passo está no LEIAME.

## Uso de inteligência artificial

A tradução foi feita com ajuda de IA, sob direção e revisão humana:

- **Claude (Anthropic):** tradução e revisão do texto com japonês, inglês e português
  lado a lado; gráficos montados com as letras originais do jogo; ferramentas,
  montagem do patch e testes em emulador.
- **Direção e revisão humana (Epion, Setor 16):** decisões de nomes, tom e
  tratamento, revisão do texto e testes jogando.

## Créditos

- **Epion (Setor 16):** tradução, direção do projeto, revisão e testes.
- **Eebit (fe11-us):** descompilação usada como referência técnica. O patch não usa
  código dela.
- **Language of the Emblem, Pegasus Knight e Fire Emblem Wiki:** roteiros do jogo
  original usados para comparação.
- **melonDS, ndspy e translate-retro-game:** emulador e ferramentas usados no trabalho.

A tradução foi feita do zero: nenhum texto, fonte ou gráfico de traduções
anteriores foi usado.

O conteúdo próprio deste repositório está sob a [licença MIT](LICENSE).
Fire Emblem e todo o conteúdo do jogo pertencem aos seus donos (Nintendo e
Intelligent Systems). Esta é uma tradução de fã, sem fins lucrativos e sem
relação com eles.

---

### English

Brazilian Portuguese translation of *Fire Emblem: Shadow Dragon* (Nintendo DS) by
Setor 16, released as *Dragão das Sombras*. The text was checked against both the
Japanese and the American scripts, and the in-game graphics were redone in Portuguese.
Download the BPS patch from [Releases](../../releases/latest) and apply it to the clean
American ROM *Fire Emblem: Shadow Dragon (USA)* (CRC32 `FED8157C`). Made with AI
assistance (Claude) under human direction and review. The game has not been beaten from start to finish with the patch yet, nor tested on real hardware. No ROM is included.
