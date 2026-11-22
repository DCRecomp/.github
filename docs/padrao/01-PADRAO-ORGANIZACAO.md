# Padrão DCRecomp: organização de projeto

Levantado em 2026-11-22 a partir de `C:\Source\recomp-BStinger` (BS, Blue Stinger, branch `master` + branches
`imagens-disco` e `n9-8`) e `C:\Source\recomp-head-hunter` (HH, Head Hunter, branch `main`), mais o repositório da
organização `C:\Source\DCRecomp-github` (`docs/STARTING-A-RECOMP.md`, `CONTRIBUTING.md`).

Legenda: **[igual]** os dois projetos já fazem assim · **[HH]**/**[BS]** só um faz, e é o escolhido ·
**[novo]** recomendação para unificar o que hoje diverge.

---

## 1. Nomes

| Item | Padrão | Exemplo (HH / BS) |
|---|---|---|
| Repositório GitHub | `DCRecomp/<NomeDoJogo>Recomp` **[igual]** | `HeadHunterRecomp`, `BlueStingerRecomp` |
| Pasta local | `C:\Source\recomp-<nome-curto>` **[igual]** | `recomp-head-hunter`, `recomp-BStinger` |
| Nome do produto | `<Nome do Jogo> Recompiled` **[igual]** | `Head Hunter Recompiled` |
| Projeto CMake | `<NomeDoJogo>Recompiled` **[igual]** | `HeadHunterRecompiled` |
| Sigla (2 letras) | prefixo de ferramentas, variáveis e etapas **[igual]** | `hh`, `bs` |
| Ferramentas CLI | `<sigla>-extract`, `<sigla>-recomp`, `<sigla>-disasm`, `<sigla>-builder` **[igual]** | `hh-builder.exe` |
| Janelas do Builder | `<NomeDoJogo>-Recompiler.exe`, `<NomeDoJogo>-Developer.exe` **[igual]** | `HeadHunter-Recompiler.exe` |
| Executável do jogo | `<NomeDoJogo>.exe` **[igual]** | `HeadHunter.exe`, `BlueStinger.exe` |
| Variáveis de ambiente | `<SIGLA>_<NOME>` (ex.: `HH_VCVARS_PATH`, `BS_DISC_IMAGE`) **[igual]** | |
| Branch principal | `main` **[novo]** (HH usa `main`, BS usa `master`) | |
| Licença | MIT, arquivo `LICENSE` só com o texto **[igual]** | |
| Topics GitHub | `dreamcast`, `sh4`, `static-recompilation`, `game-preservation`, gênero **[igual]** | |

## 2. Estrutura de pastas

Versionadas **[igual]**, com o papel de cada uma:

```
app/            executável do jogo (host SDL3), recursos (app/res: ícone ORIGINAL, nunca arte do jogo)
builder/        Recompiler (janela), Developer, <sigla>-builder (CLI), instalador e textos (builder/ui)
translator/     decodificador SH-4, análise, gerador de C++20
runtime/        runtime recompilado/híbrido: encolhe até sumir do produto
native/         sistemas definitivos (arquivos, tempo, controles, saves, vídeo, áudio, render, gameplay elevado)
transitional/   adaptadores guest/nativo temporários
legacy/         simulação temporária do console, fora do produto final
config/         metadados por versão/disco: hashes, tamanhos, endereços, fronteiras. NUNCA bytes do jogo
cmake/          módulos CMake (guarda do produto)
tools/          extractor, dev/ (oráculos, suítes, revisão Codex), dist/ (make_builder, make_preview, recomplauncher.json, LEIA-ME)
tests/          unit/ (sem dados do jogo), diff/ (contra o Flycast), dist/, campanha
third_party/    dependências com licenses/ e README.md (versão, origem, licença, motivo)
docs/           planos, relatórios, ADRs, licenças de terceiros
```

Locais e ignoradas pelo Git **[igual]**: `ISO/`, `BIOS/`, `game-data/`, `generated/`, `analysis/`, `snapshots/`,
`reviews/`, `saves/`, `campanhas/`, `build/`, `dist/`, `tmp/`, `icone-local/`, `mods-padrao/*/` (texto derivado do jogo).

Configuração por versão: `config/<jogo>_<regiao>.toml` **[novo]** (BS: `bluestinger_us.toml`, `fronteiras_us.toml`;
HH: `headhunter.toml` + `config/discs/`). Jogo de vários discos: `config/discs/<discoN>.toml`.

### `.gitignore` mínimo **[igual, unindo os dois]**

```gitignore
# NUNCA versionar dados do jogo
/ISO/
/BIOS/
*.cdi
*.gdi
*.chd
*.iso
*.bin
*.raw
*.img
dc_boot*
dc_flash*
/game-data/
/generated/
/analysis/
/snapshots/
/saves/
/campanhas/
/reviews/
/mods-padrao/*/
/icone-local/
# saídas e temporários (nada é criado fora da pasta de trabalho)
/build/
/dist/
/tmp/
*.log
*.exe
*.dll
CMakeUserPresets.json
__pycache__/
```

## 3. Documentos da raiz

| Arquivo | Conteúdo | Origem |
|---|---|---|
| `README.md` | para o jogador primeiro (ver seção 4) | [HH] |
| `LEGAL.md` | o que nunca versionar, licenças e referências (Flycast/dream-recomp só como processo externo) | [igual] |
| `LICENSE` | MIT puro | [igual] |
| `ARCHITECTURE.md` | objetivo, estratégia em três camadas (legacy → transitional → native), componentes, decisões, prova de equivalência | [igual] |
| `ROADMAP.md` | plano mestre: portões globais, tabela de etapas com validação mínima, uma seção por etapa (entregáveis + critério de saída), reuso da referência, política de decisões | [HH] (no BS está em `docs/PLANO-PORT-NATIVO.md`) |
| `STATUS.md` | fonte autoritativa: tabela "Etapa / Estado / Evidência", depois "Fatos já verificados" com data, comando, resultado e limitações | [igual] |
| `AGENTS.md` | regras para agentes de IA (protocolo de início, autonomia, regras permanentes, saída obrigatória) | [HH] |
| `CLAUDE.md` | uma linha: "Leia e siga `AGENTS.md`" **[novo]** (o BS tem tudo no CLAUDE.md; o HH tem tudo no AGENTS.md) | |
| `VERSION` | só o número do produto, ex.: `0.12.0` | [HH] (o BS passa `-Versao` ao `make_builder`) |
| `.recomp.json` | perfil do [recomp.fyi](https://recomp.fyi) | [BS] (falta no HH) |
| `CMakeLists.txt`, `CMakePresets.json` | presets `vs`/`msvc-debug`/`msvc-release`/`msvc-validacao` | [igual] |
| `.gitattributes` | finais de linha | [BS] |

## 4. README (modelo do HH)

1. Título `# <Nome do Jogo> Recompiled` e o selo "Get it on RecompLauncher" logo abaixo (HTML exato em `02`).
2. Uma frase: o jogo rodando **nativo**, sem emulador, compilado dos **seus próprios discos**; o repositório não contém o jogo.
3. Bloco de estado (`> **Estado: pré-lançamento (beta de testes).** ...`).
4. *English summary at the end.*
5. **Como testar, passo a passo**: tabela do que precisa (Windows, disco com serial/versão exata, Build Tools ou
   compilador portátil, FFmpeg opcional, Vulkan, espaço) → baixar o Builder → gerar o jogo → jogar (tabela de controles,
   `controles.toml`, local dos saves).
6. **O que testar** (lista numerada) e **Problemas conhecidos** (por versão).
7. **Como relatar um problema**: versão (`VERSAO.txt`), hardware, onde no jogo, log do Builder; **não anexar** disco, `data` nem exe gerado.
8. **Estado do projeto**: tabela "Parte / Situação" (pronto, em andamento, planejado).
9. **Para desenvolvedores**: 3 comandos (`cmake --preset`, `--build`, `ctest`) e tabela de pastas.
10. **English summary**.

## 5. Versões e releases

| Regra | Padrão |
|---|---|
| Esquema | SemVer `MAJOR.MINOR.PATCH` no arquivo `VERSION`; tag `vX.Y.Z` anotada **[novo]**. Correções rápidas: `vX.Y.Z-N` (como o BS v0.9.7-1…-5) só se for inevitável; prefira subir o PATCH |
| Antes da 1.0 | toda release é **Pre-release** no GitHub **[igual]** |
| Tag | aponta para o commit que registra a montagem no `STATUS.md` (hash e testes) **[BS]** |
| Mensagem da tag | `<Produto> <versão>: <resumo das novidades>` **[HH]** |
| Commit de versão | `Versao X.Y.Z`, só mexe no `VERSION` **[HH]** |
| Pacote | `<NomeDoJogo>-Builder-v<versão>-Windows-x64.zip` e `...-Linux-x64.tar.gz`/`.AppImage` **[HH]** (o BS usa `-win-x64`, fora do padrão da loja) |
| Hash | SHA-256 na nota da release e um arquivo `<pacote>.sha256` ao lado **[novo]** (o BS usa `SHA256SUMS-v<ver>.txt`; o launcher ignora `.sha256` com certeza, `.txt` não está na lista do guia) |
| `VERSAO.txt` no pacote | produto, `git describe`, data, runtime MSVC, tamanho do kit **[igual]** |
| `prepare.version` no perfil do launcher | a versão do produto **[HH]** (ver `02`, seção 3) |

### Nota de release (unindo os dois)

```
<1–2 frases: o que é, que é pré-lançamento/beta, que roda nativo a partir da cópia do jogador>
**Este pacote não contém o jogo.** ...
## Novidades desde a vX.Y.Z      (com links para issues)
## Requisitos
## Pacotes                       (tabela arquivo / sistema / conteúdo)
## Como usar                     (3–4 passos, conferir o hash)
## Provas desta versão           (suítes e contagens: test_builder N/0, unitários, ctest com disco, revisão Codex)
## Ressalvas conhecidas
## Procedência                   (script e commit da montagem, tamanho e SHA-256 do pacote)
## Licenças                      (pasta licencas\, marcas dos titulares, "não é parecer jurídico")
---
**English:** <resumo>
```

## 6. Etapas, planos e relatórios

| Item | Padrão |
|---|---|
| Nome da etapa | `<SIGLA>NN` e subetapas `<SIGLA>NN.M` **[HH]** (o BS mistura M0–M9 e N0–N10) |
| Estados | `PENDENTE`, `EM_ANDAMENTO`, `CONCLUIDA`, `BLOQUEADA_DECISAO`, `PROPOSTA` **[HH]** |
| Plano | `docs/planos/<SIGLA>NN-PLANO.md` **[HH]** |
| Relatório | `docs/relatorios/<SIGLA>NN-RELATORIO.md`, com os 9 itens do `AGENTS.md` do HH **[HH]** |
| ADR | `docs/ADRs/ADR-NNN-<tema>.md` **[HH]** |
| Licenças de terceiros | `docs/LICENCAS.md` + `third_party/licenses/` **[igual]** |
| Validação | V0 documentação · V1 desenvolvimento · V2 fechamento de subsistema · V3 marco crítico (regressão integral retomável) **[igual]** |
| Decisões | `D-<SIGLA>NN-N` no plano; pausa só no formato `DECISAO_NECESSARIA` **[HH]** |

Roteiro-padrão de etapas (o do HH, que já incorpora as lições do BS):

| Etapa | Conteúdo | Validação |
|---|---|---|
| 00 | Fundação e governança | V0 |
| 01 | Forense do(s) disco(s) e versão-alvo | V1 |
| 02 | Extrator, manifestos e identidade de disco | V2 |
| 03 | Decodificador e semântica SH-4 | V2 |
| 04 | Análise e geração C++20 (AOT) | V2 |
| 05 | Boot híbrido e primeiro quadro (contra o Flycast) | V2 |
| 06 | Primeira fatia jogável e Builder inicial | V2 |
| 07 | Fundação do port nativo e fronteiras medidas | V2 |
| 08 | Arquivos nativos (e troca de discos) | V2 |
| 09 | Tempo, eventos e tarefas | V2 |
| 10 | Controles (SDL3) | V2 |
| 11 | Saves | V2 |
| 12 | Vídeo/filmes | V2 |
| 13 | Render Vulkan (com recuo para software) | V2 |
| 14 | Áudio | V2 |
| 15 | Remoção do legado do produto | V3 |
| 16 | Campanha completa gravada | V3 |
| 17 | Remasterização (edições Original e Remastered) | V3 |
| 18 | Linux nativo | V3 |
| 19 | Gameplay editável e mods | V3 |
| 20 | Produto e lançamento 1.0 | V3 |

(No HH a numeração ficou fora de ordem: HH19 remaster, HH20 Linux, executadas antes da HH17. Num projeto novo, numere
na ordem de execução.)

## 7. Commits e Git

- Commit, tag, push e release **só com pedido do mantenedor** **[igual]**.
- Mensagem: `<SIGLA>NN.M: <o que mudou>` em português, **sem acentos** no título (os dois históricos fazem assim) **[igual]**;
  corpo com o que foi conferido e o resultado das suítes; trailer de coautoria.
- Ramos `backup/*` só locais **[BS]**; nada de `reset --hard`, `clean`, `checkout --` nem force-push sem autorização **[igual]**.
- Antes de cada push: varredura do que vai sair (`tools/dev/varre_publicacao.py origin/main..main` no BS) e
  `git status --short` + `git check-ignore` em amostras dos caminhos privados **[igual]**.

## 8. Regras permanentes (valem para qualquer projeto)

1. **Recompilar, nunca emular**: o código do jogo só roda como C++ gerado do SH-4; nada de interpretador no produto.
2. **Nunca versionar** disco, BIOS/flash, SDK Sega, arquivos extraídos, código gerado, saves, dumps, capturas, texto do jogo.
3. **MIT**: Flycast, dream-recomp e outros GPL só como processo externo ou referência de comportamento.
4. **Dependências** sem licença paga, royalties ou restrição à distribuição gratuita (BS, 2026-11-03).
5. **Temporários** só dentro da pasta de trabalho, em `tmp/` (BS, 2026-11-08).
6. **Evidência**: afirmação de engenharia reversa precisa de comando, artefato, hash/endereço e confirmação
   independente; identificação de função exige duas evidências independentes.
7. **Teste negativo** que falha antes da correção; nunca enfraquecer teste para aprovar.
8. **Legado e nativo lado a lado**: o nativo só vira padrão depois da equivalência comprovada.
9. **Revisão independente** com `codex exec --sandbox read-only --ephemeral` ao fim de cada sub-marco; saída em
   `reviews/`; aceitos e rejeitados no `STATUS.md`.
10. **Arte** (ícone, capa) só local a partir dos arquivos do usuário (`icone-local/`); o publicável usa desenho original.
11. **Saves** em `Documentos\DC-Recomp\<Nome do Jogo>\saves`, que sobrevivem a reinstalar e atualizar.

## 9. Divergências encontradas (para corrigir nos dois)

| # | Divergência | HH | BS | Ação sugerida |
|---|---|---|---|---|
| 1 | Branch principal | `main` | `master` | manter; novos projetos em `main` |
| 2 | Arquivo de regras do agente | `AGENTS.md` | `CLAUDE.md` | AGENTS.md + CLAUDE.md apontando para ele |
| 3 | Versão do produto | `VERSION` | `-Versao` no script | criar `VERSION` no BS |
| 4 | Nome do pacote | `-Windows-x64.zip` | `-win-x64.zip` | BS trocar na próxima release (já anotado em `docs/RECOMPLAUNCHER.md`, branch `imagens-disco`) |
| 5 | Arquivo de hash | só na nota | `SHA256SUMS-v….txt` | `<pacote>.sha256` + nota |
| 6 | `.recomp.json` | falta | tem | criar no HH |
| 7 | `recomplauncher.json` | no `main` e no zip v0.12.0 | só nos branches `imagens-disco`/`n9-8`; os zips publicados não têm | integrar no `master` do BS |
| 8 | Selo no README | tem | só no branch | integrar |
| 9 | Formatos de disco | só CDI | GDI, CUE/BIN, CHD, CDI, .zip, .7z | portar o leitor do BS para o HH |
| 10 | Compilador | só Visual Studio | compilador portátil opcional (v0.9.7-5) | portar para o HH |
| 11 | Docs de etapas | `docs/planos` + `docs/relatorios` | tudo solto em `docs/` | novos projetos pelo modelo HH |
| 12 | Etapas | HH00–HH20 | M0–M9 + N0–N10 | novos projetos `<SIGLA>NN` em ordem de execução |
| 13 | `STATUS.md` | 78 KB | 498 KB | arquivar fatos antigos por etapa em `docs/relatorios/` e manter o STATUS curto |
| 14 | Arquivos soltos na raiz do HH | `opencode-*.log`, `.pid`, `.bat` do OpenCode | — | mover para `tmp/` ou `tools/dev/` |
