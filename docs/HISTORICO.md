# CONVERGE — histórico cronológico de decisões e entregas

Registro de trabalho portátil. Horários de 29/12/2026 referem-se às sessões de concepção. Somente decisões e artefatos do projeto, não conversas privadas ou registros de identificação. Não confundir conceito com implementação.

| Momento | O que aconteceu | Resultado / estado |
| --- | --- | --- |
| 12h48 | Iniciou-se estudo de um FPS tático competitivo independente, buscando diferenciar-se de CS e Valorant sem copiar. | Novo projeto, separado de Dead Case. |
| 12h53 | Mercado avaliado: FPS de rodada, utilidades universais vs especializações, destruição/rotas, duelos compactos; diferenciação comercial não garante operação sustentável. | Recomendar testar produto pequeno e retenção antes de infraestrutura cara. Ver PESQUISA.md. |
| 12h53–55 | Quatro propostas comparadas: Circuito (terminais encadeados), Arquitetura (configuração de rotas antes de rodadas), Arsenal Modular (equipamentos universais configuráveis), Microduelo (2v2/3v3). | Circuito + Arsenal Modular escolhidos como núcleo. Arquitetura e Microduelo são ideias futuras/variações, não requisitos iniciais. |
| 12h55 | Escala de equipes expandida de 2v2 até 5v5; modo clássico de objetivo fictício adicionado ao backlog. | Prototipar 2v2/3v3 e Circuito primeiro, 5v5 e clássico depois. |
| 12h57 | Nome de trabalho CONVERGE, grafite com azul elétrico ou laranja cobre. Escolha de personagens independente de habilidades. | Identidade inicial. Nomes próprios ainda não aprovados; marca não verificada. |
| 12h57–13h40 | Primeira proposta de quatro módulos universais: ECO, ÂNCORA, PRISMA, FLUXO; escolha de dois slots, orçamento experimental. Prompts de elenco, menu de módulos, gameplay e teaser entregues. | Conceitos e hipóteses de balanceamento, sem implementação. |
| 14h17 | Seis imagens externas foram avaliadas: estilo excessivamente militar fotorrealista, personagens com coletes similares, mapas cinza e nomes que coincidiam com outros jogos. | Direção reprovada. Novo requisito: 3D cartunesco adulto, menos realista, original; proibição explícita de nomes copiados. |
| 14h25 | Nova referência cartunesca trouxe roupas urbanas tecnológicas, massas de cabelo e faces expressivas, azul/cobre, blocos de cor e mapa mais legível. | Referência promissora; ajustes de silhueta e acessórios sem modificar hitboxes; não é aprovação de asset integrado. Papéis exibidos devem ser derivados do kit, não fixos. |
| 14h26 | Confirmada preferência por preservar kits da proposta anterior. | ECO/ÂNCORA/PRISMA/FLUXO permanecem nomes de trabalho; 2 slots, 5 pontos, custos 2/3/2/2 são hipótese a testar. |
| 14h27–29 | Prompt de jogo em 3v3 no Circuito e conceito de trailer de 60 s (kits, terminais, modos futuros). | Referências conceituais; publicidade só com indicação de material não implementado. |
| 14h30–32 | Fechado pacote mínimo inicial e prompt mestre em 10 pranchas. | 2 operadores, rig, braços 1P, props fictícios, 4 módulos, terminal, mapa modular, animações, HUD. Ver BRIEF_FLOW.md. |
| 14h35–46 | Repositório próprio solicitado e disponibilizado; publicado bootstrap documental, com nove perfis e nove skills. | Commit inicial ef407c40 e estrutura 523e27e4: 32 arquivos verificados. Ainda não há projeto Godot ou jogo testável. |
| 14h47 | Solicitada garantia de histórico, skills e continuidade completa. | Histórico consolidado, memória por agente, regras de atualização durável. |

## Continuidade
Escreva uma nova entrada por mudança de requisito, milestone ou decisão técnica com data, ID C, decisão, SHA, evidência verificável, resultado e próxima ação. Use DECISOES.md para decisões normativas e HANDOFF.md para estado atual. Não apague tentativas rejeitadas: elas evitam repetição. Registros de mídia e arquivos privados só podem ser publicados se autorizados.

## 29/12, 15h09 — Acervo de conceitos
Upload 6a50d2c4e00f12fd7e6e8cad30940f377f99ae31; revisadas 12 imagens, 11 únicas, incluindo uma reprovada; 9 recortes por agente, skills e perfis vinculados, leitura e evidências obrigatórias. [Catálogo](../Converge_concepts/README.md). Originais preservados e excluídos da importação. Nenhuma mudança de código/runtime.

| 29/12, 19h18 | Organização econômica de agentes | Supervisor Sol médio, oito especialistas Luna baixo, no máximo dois ativos; HOLD sem produção autorizada. |
