# Prompt padrão: nova recompilação DCRecomp

Como usar: crie a pasta `C:\Source\recomp-<nome-curto>`, ponha o(s) disco(s) em `ISO\`, troque os campos `<...>` do
bloco abaixo e cole o bloco inteiro como primeira mensagem para o agente (Claude Code, Codex ou OpenCode) aberto nessa
pasta. O prompt faz o agente montar a fundação, a forense do disco e o **plano detalhado**, e parar para você aprovar o
plano antes de escrever o recompilador.

---

```text
Você vai iniciar o projeto <Nome do Jogo> Recompiled: recompilação estática (AOT) de <Nome do Jogo> (Sega Dreamcast,
SH-4) para um executável nativo de Windows x64 em C++20, no padrão da organização DCRecomp. Recompilar, nunca emular.

## Dados do projeto

- Jogo: <Nome do Jogo> (<ano>, <gênero>)
- Versão-alvo: <região> <serial> V<versão> (<n> disco(s))
- Imagens locais (privadas, nunca versionar): <ISO\<arquivo1>.cdi|gdi|chd> [, <ISO\<arquivo2>...>]
- Pasta de trabalho: C:\Source\recomp-<nome-curto>
- Repositório futuro: DCRecomp/<NomeDoJogo>Recomp (não criar nem publicar nada sem meu pedido)
- Sigla: <xx> (ferramentas <xx>-extract, <xx>-recomp, <xx>-disasm, <xx>-builder; etapas <XX>00..<XX>20;
  variáveis <XX>_*; executável <NomeDoJogo>.exe)
- Mantenedor: rodrigo-mendonca. Idioma dos documentos: português do Brasil, com resumo em inglês no README.

## Referências (somente leitura: nunca altere estas pastas)

1. C:\Source\DCRecomp-github\docs\padrao\01-PADRAO-ORGANIZACAO.md, 02-PUBLICACAO-RECOMPSTORE.md e modelos\
   (também em https://github.com/DCRecomp/.github/tree/main/docs/padrao): o padrão obrigatório de nomes, pastas, documentos, versões, releases e RecompLauncher.
2. C:\Source\recomp-head-hunter (MIT): modelo de governança. Leia AGENTS.md, ROADMAP.md, ARCHITECTURE.md, LEGAL.md,
   o começo do STATUS.md, docs/planos/COMPARACAO-BSTINGER.md e docs/relatorios/HH00..HH02.
3. C:\Source\recomp-BStinger (MIT): referência técnica principal (extrator com GDI/CUE/CHD/CDI/zip/7z, decodificador,
   analisador, gerador, runtime, Builder, instalador, compilador portátil, suítes). Leia README.md, CLAUDE.md,
   ARCHITECTURE.md e o docs/ das etapas equivalentes antes de cada etapa.
4. C:\Source\DCRecomp-github\docs\STARTING-A-RECOMP.md e CONTRIBUTING.md: regras da organização.
5. Flycast e dream-recomp (GPL-2.0): só oráculo/processo externo. Nunca copiar nem ligar código deles.

Código genérico das referências MIT pode ser portado com atribuição por arquivo em third_party/README.md e
docs/LICENCAS.md. Não copie nada específico de outro jogo (endereços, tabelas, nomes de funções).

## Regras permanentes (copie para o AGENTS.md do projeto)

- Recompilar, nunca emular: nenhum interpretador de SH-4/ARM7 no executável do jogo; o executor de passo único é só
  oráculo de teste.
- Nunca versionar: imagens de disco, BIOS/flash, SDK Sega, arquivos extraídos, código gerado, saves, dumps, capturas,
  texto ou transcrição do jogo, arte do jogo. config/ guarda só metadados (hashes, tamanhos, endereços).
- Dependências sem licença paga, royalties ou restrição à distribuição gratuita; permissivas preferidas.
- Nada criado fora da pasta de trabalho: temporários, logs, worktrees e evidências em tmp/ (ignorado).
- Toda afirmação de engenharia reversa tem comando, artefato, hash/endereço e confirmação independente; identificar
  função exige duas evidências independentes. Sem isso é hipótese.
- Mudança de comportamento tem teste negativo que falha antes da correção. Nunca enfraquecer teste para aprovar.
- Legado e nativo lado a lado; o nativo só vira padrão com equivalência comprovada.
- Revisão independente com `codex exec --sandbox read-only --ephemeral` ao fim de cada sub-marco, saída em reviews/,
  achados aceitos e rejeitados no STATUS.md. Se o Codex não estiver disponível, registre e siga.
- Nunca despeje um disco ou binário no contexto: leituras limitadas por offset/tamanho e hashes em streaming.
- Não invente comandos, flags, formatos, símbolos nem saídas: confirme no --help, no fonte ou na documentação.
- Commits, tags, push, releases e PRs só com pedido explícito meu. Nada de reset --hard, clean, checkout -- ou force-push.

## Trabalho desta primeira sessão

### Fase A — Fundação (<XX>00, validação V0)
1. git init (branch main), estrutura de pastas do padrão (01, seção 2), .gitignore do padrão, .gitattributes,
   LICENSE (MIT puro), LEGAL.md, README.md (esqueleto no modelo do HH), CMakeLists.txt + CMakePresets.json mínimos
   (presets vs, msvc-debug, msvc-release, msvc-validacao), teste smoke, VERSION = 0.1.0, .recomp.json a partir de
   modelos/recomp.json, tools/dist/recomplauncher.json a partir de modelos/recomplauncher.json (formatos de disco,
   número de discos e caminhos deste jogo).
2. AGENTS.md (no modelo do HH, com as regras acima e os protocolos de início, autonomia, decisão e saída por etapa) e
   CLAUDE.md com uma linha apontando para o AGENTS.md.
3. Prove que os caminhos privados são recusados: `git status --short` e `git check-ignore -v` em amostras de ISO/,
   game-data/, generated/, analysis/, tmp/.

### Fase B — Forense do disco (<XX>01, validação V1)
Use primeiro o extrator já compilado do Blue Stinger, sem alterá-lo:
`C:\Source\recomp-BStinger\build\msvc-release\tools\extractor\bs-extract.exe --info "<imagem>"`
(se não existir, leia tools/extractor do BS e planeje o <xx>-extract). Registre, para cada disco:
- formato, faixas/sessões, IP.BIN (produto, versão, data, região, área de boot), nome e tamanho do executável de boot;
- SHA-256 do 1ST_READ.BIN e se está embaralhado (scrambled);
- endereço base e entry point; se é SH-4 puro (Katana) ou Windows CE (WinCE muda o plano inteiro: pare e avise);
- lista de arquivos do disco com tamanhos e extensões, agrupada por tipo provável (filmes, áudio, texturas, modelos,
  drivers de som como *.DRV, overlays/executáveis extras);
- formato dos filmes (Sofdec SFD, 4X Movie ou outro), driver de áudio (Manatee, AUDIO64 ou outro) e bibliotecas do SDK
  visíveis por strings (Kamui/Ninja, versões de pd, bu, gd);
- diferenças entre discos (se houver mais de um) e entre esta versão e outras regiões conhecidas;
- confirmação por uma segunda ferramenta independente (hash e listagem).
Saída: docs/relatorios/<XX>01-RELATORIO.md (só metadados, nada de bytes do jogo) e config/<jogo>_<regiao>.toml.

### Fase C — Plano detalhado (o entregável principal)
Com o que a forense mostrou e o que o BS e o HH já resolveram, escreva:

1. ROADMAP.md no formato do HH: portões globais; tabela de etapas <XX>00–<XX>20 na ordem de execução do padrão
   (01, seção 6), cada uma com validação mínima V0–V3; uma seção por etapa com entregáveis e critério de saída
   objetivo; a tabela "Reuso da referência MIT" dizendo, por etapa, qual pasta/documento do BS ou do HH será portado e
   o que é novo neste jogo; a política de decisões.
2. ARCHITECTURE.md: objetivo final; estratégia em três camadas (legacy → transitional → native); componentes;
   decisões iniciais numeradas (D1..Dn) com motivo; prova de equivalência (oráculo Flycast, roteiros por passo de jogo,
   hash de estado por passo, quadros de referência); critério operacional final.
3. docs/planos/<XX>02-PLANO.md até <XX>06-PLANO.md (extração até a primeira fatia jogável) com: tarefas em ordem,
   arquivos a criar, componente de referência a portar, testes (positivos e negativos), comandos de validação, riscos e
   como medir o critério de saída.
4. docs/planos/RISCOS.md: tabela risco / evidência / impacto / mitigação / etapa, cobrindo no mínimo: executável
   embaralhado ou overlays, código auto-modificável ou carregado em tempo de execução, tabelas de salto indiretas,
   formato de filme e áudio, uso de hardware direto fora do SDK, vários discos, diferenças entre regiões,
   dependências com licença incompatível (codecs), tempo de compilação na máquina do jogador.
5. docs/planos/COMPARACAO-REFERENCIAS.md: o que este jogo tem igual/diferente do Blue Stinger e do Head Hunter, e
   quanto de cada etapa deve ser reuso direto, adaptação ou trabalho novo (estimativa relativa, sem inventar datas).
6. STATUS.md: tabela "Etapa / Estado / Evidência" (<XX>00 e <XX>01 CONCLUIDA se os critérios passaram, <XX>02
   PENDENTE, demais PENDENTE) e "Fatos já verificados" com data, comando e resultado.
7. Publicação desde o início (02-PUBLICACAO-RECOMPSTORE.md): o plano da etapa do Builder já prevê
   `--progresso-launcher`, `--documentos`, `--compilador-portatil`, GDI/CUE/CHD/CDI/zip/7z, exit_codes 0/3/1/2,
   logs em logs/*.log, RECOMPLAUNCHER_MODE/RECOMPLAUNCHER_PAD, saves em Documentos\DC-Recomp\<Nome do Jogo>\saves,
   e o pacote <NomeDoJogo>-Builder-v<versão>-Windows-x64.zip com o recomplauncher.json no topo.

### Ao terminar
Pare e me entregue, nesta ordem:
1. Resumo da forense (tabela por disco) e o que ela muda em relação ao BS e ao HH.
2. Lista dos arquivos criados.
3. As decisões que só eu posso tomar, cada uma no formato:
   DECISAO_NECESSARIA — <XX>NN
   Pergunta: ...
   Recomendação: ...
   Opções: ...
   Trabalho já concluído: ...
   (no mínimo: versão/região-alvo e outras versões futuras; edições Original/Remastered; prioridade do Linux;
   codec de filmes; o que entra na primeira Preview).
4. Os riscos altos e o próximo passo que você executará depois da minha aprovação do plano.

Não comece o <XX>02 antes da minha aprovação do plano. Não faça commit.
```

---

## Depois da aprovação

Mensagem curta para a continuação contínua (o mesmo protocolo do HH):

```text
Plano aprovado com estas decisões: <decisões>. Registre-as no ROADMAP.md, no STATUS.md e nos planos afetados e siga o
protocolo do AGENTS.md: retome a primeira etapa que não está CONCLUIDA e continue sequencialmente, gerando o relatório
de cada etapa, até uma DECISAO_NECESSARIA real. Commits só quando eu pedir.
```
