# CONVERGE — instruções obrigatórias de produção

Este repositório é independente do DEAD CASE. Não leia, importe ou modifique aquele projeto para produzir aqui. Consulte o estado atual, não presuma que conceitos são implementações.

## Leitura e decisão
Em cada nova sessão, leia [GDD](docs/GDD.md), [roadmap](docs/ROADMAP.md), [contrato de aceite](docs/QA_ACEITE.md), [handoff](docs/HANDOFF.md) [registro de decisões](docs/DECISOES.md), [histórico cronológico](docs/HISTORICO.md) e [memória por agente](docs/agentes/MEMORIAS.md). Consulte apenas as seções pertinentes de [engenharia](docs/ENGENHARIA.md), [direção de arte](docs/DIRECAO_DE_ARTE.md) e [pesquisa](docs/PESQUISA.md) durante o lote. O [índice de agentes](docs/agentes/README.md) roteia a especialidade. Use a skill converge-production antes de começar e encerrar cada lote; selecione outras skills por necessidade. As definições em .codex/agents são perfis utilizáveis por harnesses compatíveis, não agentes executando continuamente.

## Produto e regras não negociáveis
- 3D cartunesco adulto, identidade original, grafite/azul elétrico/cobre. Nunca copie nomes, personagens, poderes, mapas, interfaces ou logos de jogos existentes. As referências indicam legibilidade, qualidade e princípios, não reprodução.
- Diferencial: dois módulos intercambiáveis por lado, orçamento comum, independentes da aparência. **D10**: catálogos próprios de ataque/defesa com troca automática de lado; ler [contrato de kits por lado](docs/KITS_POR_LADO.md) em todo lote de módulos ou rodadas. Modo Circuito com terminais encadeados; 2v2/3v3 primeiro, 5v5 e modo clássico depois. Não criar classes fixas, pay-to-win, loja, ranqueada ou dezenas de mapas antes de provar retenção.
- Preserve decisões aprovadas, diferencie hipóteses, protótipo e aceite. Não apresente maquete, render, teste sintético ou perfil de agente como jogo pronto.
- Backlog para PC modesto; Godot 4/GDScript e Compatibility são direção inicial, não benchmark. Escopo: primeiro loop local testável, depois rede. Recursos e colisões de gameplay consistentes; visuais não alteram hitboxes.
- Usar apenas assets originais ou com licença adequada, registrando origem, autor, licença, alterações e uso/redistribuição. Não copie música, assets, mapas ou nomes de jogos. Não publique material privado, credenciais ou arquivos sem autorização.

## Ciclo de produção e agentes
Aplique [orquestração supervisionada e econômica](docs/agentes/ORQUESTRACAO_SUPERVISIONADA.md) e [estado dos trabalhadores](docs/agentes/STATUS_TRABALHADORES.md): supervisor Sol médio Standard, especialistas Luna 5.6 baixo Standard, máximo dois ativos, sem aninhamento. HOLD até autorização e preflight. Quota compartilhada; não executar os dois projetos simultaneamente sem autorização. O orquestrador mantém contexto, decide, testa, integra e registra. Consulte converge_research para dúvidas relevantes ou revisão de marco. Quando delegar, envie ID da tarefa, HEAD, arquivo permitido, critério de aceite e restrições; não permita edições concorrentes no mesmo arquivo. Se os perfis não existirem no harness, não iniciar implementação com modelo substituto; registrar HOLD e solicitar orientação. Não abra novas frentes sem necessidade. Não gaste tempo reapresentando estudos já resolvidos. Faça alteração mínima, teste entrada real, regressão, commit e atualização do handoff e histórico dos agentes; não declare aprovado sem evidência correspondente. Se bloqueado, registre a razão e siga uma tarefa elegível; não descarte requisitos.

Não execute ação fora do escopo ou compra/serviço externo sem autorização. Sem reset, rebase destrutivo, force push, merge não revisado ou mudança de licença por conta própria. Não publique mídia promocional que possa ser confundida com gameplay implementado.

## Acervo visual obrigatório por agente

O [catálogo Converge_concepts](Converge_concepts/README.md) dá os IDs CV-C e links aos índices de cada um dos nove perfis. Antes de qualquer lote, leia o catálogo e abra as pranchas pertinentes ao papel. Inclua IDs no briefing de agentes e registro de aceite, seja qual for o harness. Preserve originais, ignore duplicata CV-C07, mantenha CV-C03 apenas como exemplo de estilo reprovado, e use CV-C10 + GDD para os quatro módulos. Não confunda imagens ilustrativas com código ou arte 3D. Decisões humanas, GDD e roadmap prevalecem; não iniciar produção antes de autorização nem deslocar C0–C2 por arte. As imagens de referência não entram na build. Consulte origin/main se uma frente não tiver o acervo.

## D08 — arquitetura variável obrigatória
Ler [contrato de arquitetura](docs/ARQUITETURA_VARIAVEL.md) no lote de mapa/rodada. Incorporar configurações ao loop C2 e geometria C4. Vértice V02 rejeitado pelo usuário como layout simplista, não integrar como mapa final. Não confundir laboratório com produção.

## Animações FPS — evidência visual obrigatória
Antes de qualquer lote de animação de primeira pessoa, leia [REA e laboratório visual](docs/REA_ANIMACAO_FPS.md). Preserve os modelos aprovados e valide a anatomia da mão digital em estudo neutro, depois em quadros e vídeo da própria arte. Não copiar arquivos proprietários nem inspecionar executáveis, memória ou anticheat de jogos externos. O REA local permanece ferramenta de pesquisa autorizada; esta regra não revoga o HOLD da produção.

## Pesquisa técnica REA — referência VALORANT
Consulte [estudo verificado](docs/REA_VALORANT_ESTUDO.md) na área do lote (dados, mapa, personagens, UI, animação, performance ou QA). Aplique somente princípios e critérios de aceite à arte e código originais do CONVERGE. Preserve o HOLD; não reabra trabalho nem tente acessar o cliente proprietário. Leia apenas a linha pertinente da matriz para economizar tokens.

## REA disponível ao Codex
Para inspeções relevantes de artefatos próprios/autorizados, use a skill [converge-rea](.agents/skills/converge-rea/SKILL.md) e o [guia de integração oficial](docs/REA_CODEX.md). Se o MCP/plug-in não estiver presente, use a CLI fixada na versão 7.1.0 sob demanda; confirme a execução real e registre a evidência. Não iniciar o jogo ou a produção para instalar/verificar a ferramenta. O supervisor controla o uso para evitar leituras redundantes e autoriza somente arquivos pertinentes. HOLD permanece válido.

## Sculta — modelagem 3D
Quando houver lote autorizado de arte ou ambiente, consulte [Sculta no Codex](docs/SCULTA_CODEX.md) e a [skill oficial Sculta](.agents/skills/sculta/SKILL.md). Use o MCP fixado em 0.6.0 ou a CLI equivalente para geometria de jogo, props cosméticos fictícios não funcionais e cenário; revisão visual no Blender/Godot e REA complementar. Evite usar como substituto de rig humano, animação, arte aprovada ou para engenharia de dispositivos reais de dano. A instalação não revoga HOLD nem autoriza outras frentes.

## Gabarito visual FPS aprovado
Antes de qualquer alteração de viewmodel, ler [gabarito visual aprovado](docs/GABARITO_VISUAL_FPS.md). Validar a aplicação em arte original/licenciada; manter os arquivos proprietários isolados e o HOLD das demais frentes.
