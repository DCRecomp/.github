# Padrão DCRecomp: publicação na Recomp Store (RecompLauncher)

Fontes: guia oficial copiado em `recomp-head-hunter\tmp\recompstore\DEVELOPERS.md` e
`recomp-BStinger\tmp\recompstore\agent.md` (versão de 2026-11-17, launcher 0.90 Beta 27); perfil publicado do HH
(`tools/dist/recomplauncher.json`, release v0.12.0); perfil do BS no branch `imagens-disco` (`docs/RECOMPLAUNCHER.md`,
2026-11-22, ainda não publicado). Antes de cada projeto novo, confira se o guia mudou em
https://recomplauncher.com/sdk.

## 1. Como a loja funciona (resumo do guia)

- O launcher instala e atualiza **direto das releases do GitHub** do projeto. Nada passa pela loja.
- Ele escolhe o arquivo pelo nome (`Windows`, `Linux`, `x64`, `arm64`) e confere o SHA-256 que o GitHub guarda.
- Arquivos com `debug`, `symbols`, `pdb`, `source` no nome e `.sha256`, `.sig`, `.asc` nunca são tomados como o jogo.
- Atualização descompacta **por cima** da pasta: não leve arquivo de configuração do jogador dentro do zip.
- `recomplauncher.json` **no topo do zip**, ao lado dos programas.
- **Pre-release = beta**: o launcher instala a última release completa; a pre-release só aparece se a loja abrir como
  beta. ⚠️ Todas as releases do HH e do BS são pre-release; como o launcher se comporta sem nenhuma release completa não
  está no guia: confirmar com a loja antes da 1.0.
- Listagem: "Submit a Game" em recomplauncher.com com o repo. Conta grátis de desenvolvedor em
  https://recomplauncher.com/dev reivindica a página (selo Verified).
- Conferência local: launcher → Settings → Developers → Developer tools → "Add a build" (aba Developer mostra erros).

## 2. Checklist de cada release

1. `VERSION` atualizado e commit `Versao X.Y.Z`.
2. `make_builder.ps1 -Zip` (HH) / `-Versao vX.Y.Z` (BS) numa árvore limpa: o script já recusa bytes do jogo, caminhos da
   máquina de desenvolvimento, ícone local e marcador `@VERSAO@` não substituído.
3. Pacote: `<NomeDoJogo>-Builder-v<versão>-Windows-x64.zip` com, no topo: `<NomeDoJogo>-Recompiler.exe`,
   `<NomeDoJogo>-Developer.exe`, `<sigla>-builder.exe`, runtime MSVC, `kit\`, `licencas\`, `LEIA-ME.txt`,
   `VERSAO.txt`, **`recomplauncher.json`**.
4. Validar o perfil contra o esquema oficial
   (`https://raw.githubusercontent.com/elripalda/RecompLauncher-SDK/main/schema/recomplauncher.json`) com `jsonschema`
   (o BS tem `tmp\recompstore\valida_manifesto.py`; o HH tem o teste `hh18_recomplauncher` com `HH_RECOMPLAUNCHER_SCHEMA`).
5. Teste de ponta a ponta: zip descompactado → etapa `prepare` com os argumentos do perfil → código 0 → jogo abre pelo
   `start.program`.
6. `test_builder` e unitários verdes; revisão Codex se houve código novo.
7. Varredura de publicação no que vai para o remoto; registrar no `STATUS.md` o commit, tamanho e SHA-256 do zip;
   a tag aponta para esse registro.
8. Release no GitHub marcada **Pre-release** (até a 1.0), nota no modelo de `01` seção 5, `<pacote>.sha256` anexado.
9. Conferir no launcher (Developer tools e depois instalando pelo Discover).

## 3. Perfil `recomplauncher.json`: modelo DCRecomp

Arquivo-fonte em `tools/dist/recomplauncher.json`, com `@VERSAO@` trocado pelo conteúdo de `VERSION` no
`make_builder.ps1` (como o HH faz). Modelo completo em `modelos/recomplauncher.json`.

```json
{
  "$schema": "https://recomplauncher.com/schema/recomplauncher.json",
  "format": 1,
  "name": "<Nome do Jogo> Recompiled",
  "repo": "DCRecomp/<NomeDoJogo>Recomp",
  "inputs": [
    {
      "id": "disc",
      "label": "Your <Nome do Jogo> disc (<região> <serial> V<versão>), as GDI, CUE/BIN, CHD or CDI, also inside .zip or .7z.",
      "role": "game",
      "formats": [{ "type": "file", "extensions": ["gdi", "cue", "chd", "cdi", "zip", "7z"] }]
    }
  ],
  "prepare": {
    "program": ["<sigla>-builder.exe"],
    "args": ["--disc", "{input:disc}", "--out", "{install}/jogo", "--documentos", "--progresso-launcher"],
    "label": "Recompiling <Nome do Jogo> from your disc",
    "timeout": 7200,
    "done": ["{install}/jogo/<NomeDoJogo>/<NomeDoJogo>.exe"],
    "version": "@VERSAO@",
    "options": [
      {
        "id": "portable_compiler",
        "label": "Use the portable compiler",
        "note": "Downloads the official Zig, CMake and Ninja (about 125 MB). Untick it if Visual Studio or its Build Tools are installed.",
        "os": ["windows"],
        "args": ["--compilador-portatil"],
        "default": true
      }
    ]
  },
  "start": { "program": ["jogo/<NomeDoJogo>/<NomeDoJogo>.exe"] },
  "saves": ["{documents}/DC-Recomp/<Nome do Jogo>/saves"],
  "exit_codes": {
    "0": "ok",
    "3": "ok",
    "1": "<Nome do Jogo> stopped with an error. If its data was damaged or removed, use Set Up Again to rebuild it from your disc.",
    "2": "<Nome do Jogo> was started with options it doesn't accept."
  }
}
```

Decisões do modelo e de onde vêm:

| Campo | Escolha | Por quê |
|---|---|---|
| `inputs` em vez de `game` | [igual] | o jogo é compilado do disco no `prepare`; vários discos = um input por disco (`disc1`, `disc2`, `role: "disc"`, como o HH) |
| Formatos | GDI, CUE, CHD, CDI, zip, 7z [BS] | o guia ("Recomp Standards") pede **CHD e GDI** para Dreamcast; só CDI (HH hoje) fica fora do padrão |
| `prepare.version` | versão do produto [HH] | o runtime vai compilado dentro do exe; com `"1"` fixo (BS) quem atualiza pelo launcher fica com o jogo da versão antiga até mandar refazer |
| `timeout` | 7200 [HH] | máquina simples pode passar de 1 h (o BS usa 3600) |
| `done` | o exe gerado (+ manifesto dos dados, se houver) [igual] | sem ele o launcher não sabe que já está instalado |
| `--documentos` | saves em Documentos [HH] | o mesmo lugar do Recompiler; o BS ainda não tem a opção no `bs-builder` |
| `--progresso-launcher` | [igual] | imprime `progress <0..1> <passo>`; sem a flag, o formato antigo não muda |
| `options` | só o que o jogador decide (compilador portátil, edição Remastered, extras que baixam algo) [BS] | opção com download leva `note` dizendo o quê e de onde; licença de terceiros leva `license` |
| `exit_codes` | 0 e 3 = `ok` [HH] | o BS ainda não declara: um Esc normal pode aparecer como queda |
| `game.dumps` | **omitir** até ter CRC32 do Redump conferido [igual] | o guia proíbe inventar valores |

## 4. Selo no README

```html
<a href="https://recomplauncher.com/game/<ID_DO_CATALOGO>"><picture><source media="(prefers-color-scheme: dark)" srcset="https://recomplauncher.com/assets/press/launcher/badge-light.svg"><img alt="Get it on RecompLauncher" src="https://recomplauncher.com/assets/press/launcher/badge-dark.svg" height="48"></picture></a>
```

O `id` sai de `https://recomplauncher.com/pc-catalog-web.json` pelo campo `repo`. Fora do catálogo: link para
`https://recomplauncher.com`. IDs atuais: `headhunterrecomp`, `bluestingerrecomp` (o BS tem uma segunda entrada,
`bluestingerrecomp-2`, com o mesmo repo, segundo o registro de 2026-11-22: pedir à loja para juntar).

## 5. Perfil `.recomp.json` (recomp.fyi)

Na raiz do repo (o BS tem; o HH ainda não). Modelo em `modelos/recomp.json` (salvar como `.recomp.json`):
`$schema`, `game`, `wikidata`, `system: "Dreamcast"`, `type: "recomp"`, `original {region, revision, serial}`,
`project`, `status`, `targets`, `toolchain`, `approach`, `maintainers`, `links`, `help`, `tags`, `notes`.

## 6. Recomp Standards: o que ainda falta nos dois

| Padrão do guia | HH | BS |
|---|---|---|
| CHD e GDI | ❌ só CDI | ✅ |
| `-Windows-x64` no nome | ✅ | ❌ `-win-x64` |
| `recomplauncher.json` no zip publicado | ✅ v0.12.0 | ❌ só no branch |
| `exit_codes` | ✅ | ❌ |
| Logs em `logs/*.log` (vão com o relatório de queda) | ❌ | ❌ stderr |
| `RECOMPLAUNCHER_MODE=bigpicture` → tela cheia e menus no controle | ❌ (plano HH19 5.7) | ❌ só no branch `n9-8` |
| `RECOMPLAUNCHER_PAD` → glifos do controle | ❌ | ❌ |
| Jogável do início ao fim só no controle (menus, sair) | parcial | parcial |
| `portable.txt` | ❌ | instalador sim, `bs-builder` não |
| Configurações em arquivo legível + `config`/`settings` no perfil (nível 2) | ❌ não há menu | ❌ (`graficos.toml` existe; falta descrever no perfil) |
| Build Linux | ❌ | v0.8.0 apenas |
| Recomp Achievements | ❌ | ❌ |
| Release completa (não pre-release) | ❌ | ❌ |
