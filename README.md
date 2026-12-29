![Xenosaga I & II — Tradução PT-BR](imagens/banner.png)

# 🌌 Xenosaga I & II (Nintendo DS) — Tradução PT-BR

![Idioma](https://img.shields.io/badge/idioma-Portugu%C3%AAs%20(BR)-009c3b)
![Plataforma](https://img.shields.io/badge/plataforma-Nintendo%20DS-555)
![Versão do jogo](https://img.shields.io/badge/vers%C3%A3o%20do%20jogo-Jap%C3%A3o-bc002d)
![Release](https://img.shields.io/github/v/release/dhverso/xenosaga-1-2-ds-ptbr?include_prereleases&label=patch)
![Uso](https://img.shields.io/badge/uso-n%C3%A3o--comercial-c0392b)

Tradução de fã do **Xenosaga I & II** (Nintendo DS), o remake dos Episódios I e II que só saiu no Japão. **Tradução
completa para o português do Brasil, feita a partir do japonês**, com os dois episódios inteiros: história, diálogos,
menus, golpes, éteres, itens, inimigos, e-mails, o **Glossário** inteiro e as imagens com texto.

*Feita por fãs, para fãs. Gratuita, sem fins lucrativos e sem nenhuma ligação com a Bandai Namco ou a Monolith Soft
(veja o aviso legal no fim desta página).*

> ✅ O jogo inteiro está traduzido, os dois episódios. Se achar algum problema, abra uma [issue](../../issues).

## 🖼️ Imagens

| | |
|:---:|:---:|
| ![Tela de título](imagens/fotos/01.jpg) | ![Cena da história](imagens/fotos/02.jpg) |
| Tela de título | Cena da história |
| ![Diálogo no mapa](imagens/fotos/03.jpg) | ![Menu de campo](imagens/fotos/04.jpg) |
| Diálogo no mapa | Menu de campo |
| ![Escolha numa conversa](imagens/fotos/11.jpg) | ![Tutorial da batalha](imagens/fotos/12.jpg) |
| Escolha numa conversa | Tutorial da batalha |

## 📥 Download

Baixe o zip na página de **[Releases](../../releases/latest)**. Ele traz o patch `.xdelta`, o `LEIA-ME.txt` com o passo
a passo e a licença.

## 🎮 O que foi traduzido

| Parte do jogo | Situação |
|---|---|
| História e diálogos dos Episódios I e II (cenas, moradores, conversas) | 100% |
| Menus, golpes, éteres, talentos, itens, equipamentos, inimigos e sistema | 100% |
| Glossário (verbetes), e-mails, aulas dos plug-ins e histórias paralelas | 100% |
| Imagens com texto (títulos dos capítulos, menus, batalha, avisos, tela de resultado, minijogos) | mais de 130 arquivos |

- **Traduzida do japonês:** este jogo nunca saiu em inglês. Cada fala foi traduzida sabendo em que ponto da história
  está, quem fala com quem e o que cada personagem já sabe.
- **Nomes da série:** personagens, lugares e termos seguem os nomes oficiais dos Episódios I e II do PlayStation 2 e
  combinam com a nossa [tradução do Xenosaga III](https://github.com/dhverso/xenosaga-3-ps2-ptbr).
- **Acentos e cedilha** na fonte do jogo, inclusive nos menus e na batalha.
- **Medidas no lugar:** cada caixa de texto, lista e menu foi medido no próprio jogo para o texto caber sem cortar.
  Alguns quadros de menu foram alargados para caber o português.
- **Glossário único:** o mesmo termo tem o mesmo nome nas falas, nos menus, nos itens e no Glossário.

### Alguns exemplos

- **Interface:** PV/PE/PA no lugar de HP/EP/AP, Impulso (Boost), Éter, Talento, Golpes, Formação.
- **Termos do mundo:** *Federation → Federação · Realian → Realiano · Song of Nephilim → Canção de Nephilim ·
  U.M.N. · Vector Industries → Indústrias Vector*.
- **Nomes próprios ficam:** personagens, naves (Woglinde, Elsa, Durandal) e termos como Zohar, Gnosis e E.S.

## 🚫 O que não foi traduzido (de propósito)

| O quê | Por quê |
|---|---|
| Nomes de personagens, naves e organizações com nome próprio | São nomes próprios, iguais em todas as versões do jogo. |
| Vídeos do jogo | Ficam como no original. |
| Logotipos, créditos e copyright | Marcas registradas e créditos ficam como no original. |
| Siglas e rótulos curtos desenhados que não cabem em português (HIT, SELECT, BG, MAIN/SUB) | Ficam como no original; o resto da batalha está em português. |

Se encontrar outra coisa em japonês ou em inglês, abra uma issue.

## 💿 O que você precisa

Você precisa da sua **própria ROM japonesa** do jogo. **Este projeto não distribui o jogo.**

| Arquivo esperado | Código | Tamanho (bytes) | CRC32 | SHA-1 |
|---|---|---|---|---|
| Xenosaga I & II (Japan).nds | AXSJ | 67108864 | `6bce1271` | `b84242a09ae8a1b665950d0c4df3e36bc5d5f560` |

## 💾 Instalação

1. Baixe o zip na página de [Releases](../../releases) e descompacte.
2. **Faça uma cópia** da sua ROM original.
3. Aplique o patch:
   - **🪟 Windows:** abra o [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher). Em *Original file*,
     escolha a **cópia** da ROM; em *XDelta patch*, o `.xdelta`. Depois clique em *Apply patch*. O Delta Patcher grava
     o resultado **por cima** do arquivo escolhido, por isso use a cópia.
   - **🐧 Linux/macOS:**
     ```
     xdelta3 -d -s "Xenosaga I & II (Japan).nds" XS12DS_PTBR.xdelta "Xenosaga I & II PT-BR.nds"
     ```
4. (Opcional) Confira a ROM traduzida com os códigos do `LEIA-ME.txt`.
5. Abra a ROM traduzida no emulador (melonDS ou DeSmuME, por exemplo) ou num flashcart.

**Saves:** o save do jogo japonês funciona na versão traduzida. No emulador, o arquivo de save segue o nome da ROM:
renomeie o `.sav` para o nome da ROM traduzida.

**Para atualizar** a partir de uma versão anterior, aplique o patch novo numa nova cópia da ROM **original** (o patch é
sempre aplicado na ROM original, nunca numa ROM já traduzida). **Para voltar ao japonês**, use a ROM original.

## 🔒 Segurança

- Baixe o patch **só pela página de [Releases](../../releases) deste repositório**.
- Faça backup do seu save antes de jogar.

## ❓ Não funcionou?

| Sintoma | Causa provável |
|---|---|
| O Delta Patcher dá erro de checksum ou "source file" | A ROM não é a japonesa original 1:1 (ou já foi traduzida antes). Confira o CRC32/SHA-1 da tabela acima. |
| Textos misturados ou estranhos depois de atualizar | Você carregou um *save state* feito com a versão anterior. Reinicie o jogo e continue pelo save normal. |
| O save não aparece | O `.sav` precisa ter o mesmo nome da ROM traduzida. |
| Tela preta ou travamento | Abra uma issue informando onde aconteceu. |

## 🐞 Achou um erro?

Abra uma [issue](../../issues/new/choose) usando o formulário "Erro na tradução". Informe a versão do patch, o
episódio, o lugar do jogo e, se puder, mande um print. Toda correção de português também é bem-vinda.

## 🙏 Créditos

- **Tradução, revisão e ferramentas:** [DHverso](https://github.com/dhverso).
- **Acompanhe o DHverso:** [site](https://dhverso.com.br), [YouTube](https://www.youtube.com/@dhversobr) e [X](https://x.com/dhverso).
- **Fontes livres (licença OFL)** usadas nas imagens traduzidas.

**Como foi feita:** a tradução usou ferramentas de IA. Todos os diálogos foram traduzidos do japonês e revisados com o
contexto da história e o jeito de falar de cada personagem, medidos para caber nas caixas e testados no melonDS. Se
achar uma frase estranha, abra uma [issue](../../issues), porque toda sugestão ajuda.

## ⚖️ Aviso legal e uso

- Esta é uma **tradução feita por fãs, para fãs**, **gratuita** e **sem fins lucrativos**.
- **Não temos nenhuma ligação** com a Bandai Namco, a Monolith Soft ou qualquer outra empresa envolvida no jogo. O
  projeto não é oficial, nem aprovado ou apoiado por elas.
- *Xenosaga I & II* e todos os nomes, marcas e personagens pertencem aos seus donos
  (© Bandai Namco Entertainment / Monolith Soft).
- O patch contém **apenas as diferenças** em relação ao jogo original e **não funciona sem uma cópia do jogo**. Nenhum
  arquivo do jogo é distribuído aqui. Não peça nem compartilhe ROMs neste repositório.
- Pode usar e compartilhar o patch à vontade, **de graça**. Ele **não pode ser vendido** nem monetizado. Se alguém
  cobrou por ele, você foi enganado. Veja [LICENSE.txt](LICENSE.txt).
- Se você é detentor de algum direito e quer que algo seja retirado, abra uma issue ou entre em contato pelo GitHub.

Apoie a franquia comprando os jogos oficiais.
