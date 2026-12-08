# Chutô Live

**Jogos automáticos para a sua live do TikTok.** O Chutô Live coloca **jogos interativos, eventos
surpresa e ferramentas** na tela da LIVE: o chat joga comentando, os presentes viram poderes e, de tempos
em tempos, algo inesperado acontece na tela. O criador comanda tudo pelo celular — funciona no **OBS** e no
**TikTok LIVE Studio**: é só colar um link e conectar o seu @.

> **Produto comercial. Código-fonte fechado.** Este repositório é uma **vitrine** do projeto
> (o que é, como funciona e as telas). Demonstração ao vivo sob consulta.
> © José Fabiano Ribeiro Galvão — Todos os direitos reservados.
> *Projeto independente, sem qualquer vínculo com o TikTok.*

![Chutô Live — página inicial](docs/capa.png)

## O que é

Uma live parada perde audiência. O Chutô Live transforma a transmissão em um programa interativo: a cada
comentário o público participa, cada presente tem um efeito na tela e o criador troca de jogo, dispara um
evento ou liga uma ferramenta direto do celular, sem soltar o microfone.

- **16 jogos automáticos** em 6 categorias — o chat joga sozinho, comentando.
- **5 eventos surpresa** que entram no meio da live (como o *Chefão da live*).
- **11 ferramentas** de tela — timer de presentes, ranking, metas, sons e vídeos por presente e mais.
- **Painel no celular** — comanda tudo pelo navegador, com ensaio de plateia simulada antes de ir ao ar.

## Os jogos

**16 jogos, 6 categorias** (Adivinhação · Quiz e palavras · Ação · Time × Time · Todos juntos ·
Entretenimento). Cada jogo roda sozinho a partir dos comentários e dos presentes.

![16 jogos em 6 categorias](docs/jogos.png)

| | | |
|---|---|---|
| Rabisco | O Adivinhão | Revela! |
| Quiz Relâmpago | Fato ou Fake | Termo da Galera |
| Quem Sou Eu? | Chutômetro | Foguete da Galera |
| Corrida dos Patos | Cabo de Guerra | Arena Bate-Bate |
| Festa das Baratas | Bomba Relógio | Você Prefere? |
| Roda de Desafios | | |

![Jogos de quiz e palavras](docs/jogos-quiz.png)

## Comande pela palma da mão

O estúdio roda no navegador do celular: troca de jogo, solta o chefão, liga o timer, toca sons, manda
recados na tela e vê quem está mandando mais presente — tudo em três passos.

![Estúdio no celular e como funciona em 3 passos](docs/estudio.png)

## Ferramentas da live

Funcionam junto com qualquer jogo, ou sozinhas. Cada uma é um link separado: cole no OBS e arraste para onde
quiser, em quatro visuais (Escuro, Claro, Neon e Doce).

![Ferramentas: timer, sons, ranking e mais](docs/ferramentas.png)

**11 ferramentas:** timer de presentes · sons e vídeos por presente · música sem parar (Rádio Chutô) ·
lista de mídia · briga de presentes · ranking · pote de presentes · metas · alertas · estatísticas ·
chat na tela.

**5 eventos surpresa:** Chefão da live · Palavra relâmpago · Pontos em dobro · O primeiro que comentar ·
Votação do próximo jogo.

## Planos

![Planos PLUS e PRO](docs/planos.png)

Dois planos, ambos funcionando no TikTok LIVE Studio e no OBS, com o painel no celular. PIX ou cartão, sem
fidelidade e sem cobrança automática.

## Como foi construído

Monorepo em **TypeScript** (pnpm), dividido em aplicações e pacotes compartilhados:

| Parte | O que é | Stack |
|---|---|---|
| **web** | Site, estúdio do criador e overlays da live | Next.js (export estático) · TypeScript |
| **server** | Tempo real da live: conexões, placar e estado dos jogos | Fastify · WebSocket · SQLite |
| **extension** | Extensão do Chrome (**Ponte**) que conecta os eventos do TikTok à plataforma | Chrome MV3 |
| **packages/games** | Motor dos 16 jogos + simulador de plateia | TypeScript (coberto por testes) |
| **packages/shared** | Marca, tipos e regras compartilhadas entre tudo | TypeScript |

**Destaques de engenharia**

- **Motor de jogos isolado** — a lógica dos 16 jogos vive em um pacote próprio, independente de interface,
  com um **simulador de plateia** para ensaiar antes de ir ao ar e uma suíte de testes automatizados.
- **Tempo real de verdade** — overlay e estúdio conversam com o servidor por WebSocket; o placar atualiza na
  hora para todo mundo que estiver assistindo.
- **Overlays como links independentes** — cada ferramenta é uma página que entra no OBS como fonte de
  navegador, com temas intercambiáveis.
- **Ponte com o TikTok via extensão** — a captura dos eventos da live fica isolada em uma extensão MV3, sem
  acoplar a plataforma a nenhuma API não oficial.

---

Desenvolvido por **José Fabiano Ribeiro Galvão**, estudante de Análise e Desenvolvimento de Sistemas.
[LinkedIn](https://www.linkedin.com/in/josefabianogalvao) · [GitHub](https://github.com/galvaokkj)
