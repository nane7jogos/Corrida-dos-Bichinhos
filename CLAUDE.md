# Regras do Cute Race (ler antes de mexer)

Jogo 3D de corrida e pulos com Lua, Estrela, Ovelhinha, Ursinho e Corujinha.
Nome atual: **Cute Race** (antes "Corrida dos Bichinhos"), versão 19 —
6 níveis × 14 fases (84 fases), portais, orbes, moedas secretas, modo treino,
loja e ajustes. O nome do repositório e o `id` do manifesto NÃO mudaram.
Publicado como aplicativo independente (PWA) neste repositório:
https://nane7jogos.github.io/Corrida-dos-Bichinhos/

Seguir as regras gerais da Nane7jogos (`CLAUDE.md` e `NOVO-JOGO.md` do
repositório `nane7jogos.github.io`). Resumo do que vale para este jogo:

1. **Cada jogo na sua pasta ou no seu repositório.** Este jogo vive sozinho
   neste repositório. Nunca misturar arquivos de dois jogos.
2. **Service worker só do próprio jogo** (`service-worker.js` na raiz, para o
   escopo cobrir a página do jogo).
   - O nome do cache começa com o prefixo do jogo: `corrida-dos-bichinhos-`
     (hoje `corrida-dos-bichinhos-v2`; subir o número ao mudar o
     `service-worker.js`).
   - No `activate`, apagar **só** os caches com o próprio prefixo.
   - Arquivos do jogo: rede primeiro. Arquivos externos: cache primeiro.
3. **Saves com nome próprio.**
   - Prefixo de save reservado: `bichinhos3d`. Toda chave do localStorage
     deste jogo deve começar com ele.
   - Nunca usar `localStorage.clear()`.
   - Nunca apagar chaves nem caches de outro jogo.
   - Hoje o jogo ainda não grava save nenhum (não usa localStorage); o
     prefixo `bichinhos3d` está reservado para quando o save existir. Um save
     antigo é sempre convertido para o formato novo, nunca apagado.
4. **Atualizar nunca pode exigir desinstalar.** O progresso não pode se perder.
5. **Manifesto** (`manifest.webmanifest`):
   - `id`: `"/Corrida-dos-Bichinhos/"` (único, começa com `/`). Nunca `"./"`.
   - `start_url` e `scope`: `"./"`. `display`: `"fullscreen"`.
   - `orientation`: `"any"`. NUNCA `"landscape"`.
6. **Ao desinstalar um app do celular, nunca marcar "apagar dados".** Isso
   apagaria o progresso de todos os jogos ao mesmo tempo.
7. **A biblioteca 3D (Three.js) é embutida no `index.html`** — o jogo não
   depende de CDN para jogar. Não voltar a carregar a biblioteca pela
   internet: foi isso que já deixou o botão JOGAR sem função uma vez.
8. **Travamento é defeito recorrente neste jogo.** Manter: geometrias e
   materiais compartilhados, nada criado por spawn sem liberação, densidade
   de pixels limitada, sem tela cheia forçada e sem trava de orientação.

## Prefixos em uso (não mexer nos outros jogos)

| Jogo | Saves | Cache |
|---|---|---|
| Quick Duel (raiz) | `qgd-` | `qgd-` |
| SeteCraft | `setecraft`, `ilhaCfg`, `ilhaLenhador3d` | `setecraft-` |
| Parkour STAR | `pulapula3d` | `parkourstar-` |
| Vida na Cidade RP | `vidaCidadeRP`, `vidaCidadeRPon`, `vidaCidadeRPId`, `vidaCidadeRPSala`, `vidaCidadeRPBk`, `vidaCidadeRPBkT`, `vcrpCfg` | `vidacidaderp-` |
| Racha Nitro | `rachanitro-` | `rachanitro-` |
| Fábrica de Jogos | `fabrica-` | `fabrica-` |
| **Cute Race (este jogo)** | **`bichinhos3d`** (reservado; sem save ainda) | **`corrida-dos-bichinhos-`** |

## Arquivos deste repositório

- `index.html` — o jogo inteiro (biblioteca 3D embutida, música de guitarra
  sintetizada, 5 bichinhos, 6 níveis × 14 fases).
- `manifest.webmanifest` — nome, ícone e `id` do app instalado.
- `service-worker.js` — NA RAIZ, para controlar a página do jogo e o offline.
- `icon-192.png`, `icon-512.png` — ícone do jogo (a turma toda em 3D, com a
  lua cheia, fundo roxo preenchendo o quadrado inteiro).
- `icon-maskable-512.png` — ícone com margem de segurança para o formato
  redondo do Android.
- `README.md` — como jogar e como instalar.
