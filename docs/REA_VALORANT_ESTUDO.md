# CONVERGE — REA e estudo técnico do VALORANT

Data: 29/12/2026. Estado: pesquisa, não integração. Produção Codex permanece em HOLD.

## Evidência efetivamente coletada
- Ferramenta: [REA oficial](https://github.com/morluto/rea) v7.1.0, inspeção estática `inspect-artifact`.
- Fonte: [portal oficial da Riot](https://developer.riotgames.com/docs/valorant); [Public Content Catalog 8.09](https://valorant.dyn.riotcdn.net/x/content-catalog/PublicContentCatalog-release-08.09.zip). Versão histórica 08.09.00.2521387, não o catálogo atual.
- Arquivo: 509.672.170 bytes; SHA-256 `5f5582b65a3a5a9f68043422713c49c2c7cf738df346db2ca36db91169548d32`.
- REA: cobertura completa, 6.778 entradas no ZIP, 6.299 nós, 6.779 ocorrências, 6.778 arestas; 0 contradições de integridade.
- Evidência REA: `ev_19b4f2b7a5741d83877cc76c3f1c5025bea70d8a6eb7761316ed5ef112e158c9`.
- Inventário independente: 6.767 PNGs, 1 JSON, 10 diretórios. JSON contém 25 registros de personagens, 15 de mapas, 10 de modos, 34 de equipamentos, 918 de skins e 4 funções. Registros não equivalem a conteúdo ativo ou jogável.
- O catálogo não contém código do cliente, rigs, modelos 3D ou clips de animação. Não permite inferir implementação interna, físicas ou curvas reais. REA não suporta diretamente os dois MP4 de referência; os quadros foram examinados com REA-Video, conforme [laboratório de animação](REA_ANIMACAO_FPS.md).
- Nenhum executável, memória, anticheat ou recurso protegido foi inspecionado. Não importar conteúdo da Riot para a build.

## Decisão por área (consultar apenas o lote em curso)

| Área | Aplicação original no CONVERGE | Aceite |
|---|---|---|
| Dados | Identificadores estáveis por módulo, personagem, mapa e modo; separar definições de apresentação e lógica de jogo. | Alterar uma definição sem duplicar cenas ou quebrar referências. |
| Personagens | Silhuetas distintas, anatomia coerente, formas estilizadas angulares e paleta própria. Aparência não determina módulos equipáveis. | Comparação em câmera real, sem efeito de massinha. |
| Mapas | Greybox antes de acabamento; dois objetivos no mapa clássico, corredores espaçados, rotas legíveis e arquitetura variável conforme D08. | Testar todas as configurações, colisões, navegação e ausência de bloqueios. Não replicar topologia da referência. |
| UI | Tipografia, contraste, hierarquia e iconografia consistente; ícones originais reconhecíveis, menu e HUD com o mesmo sistema visual. | Testar 720p, estados de seleção, contraste e clareza do objetivo. |
| Animação | Preservar arte aceita; validar anatomia digital, poses em objetos neutros, continuidade e composição de câmera em vídeo produzido pelo jogo. | Sem dedos fundidos/flutuantes, deformações ou transições abruptas. Inspeção técnica do GLB e avaliação visual separadas. |
| Performance | Godot Compatibility; orçamento de geometria, texturas, materiais e efeitos; medir CPU/GPU e picos, sem prometer desempenho. | Medir no hardware-alvo, registrar tempo de quadro e regressões. |
| Loop | Provar Circuito e módulos intercambiáveis no protótipo local; não antecipar loja, ranqueada ou produção de dezenas de mapas. | Teste do ciclo de partida, clareza das regras e retorno do jogador. |
| Auditoria | REA para inventário e integridade de artefatos próprios compatíveis; complementar por testes no motor, vídeo e avaliação humana. | Evidência reproduzível, sem confundir integridade de arquivo com qualidade artística. |

## Fontes primárias de processo
- [Arte dos cenários](https://playvalorant.com/pt-br/news/dev/a-arte-dos-cenarios-de-mapas-em-valorant/): greybox, blockout artístico, testes iterativos e clareza.
- [Nascimento de Ascent](https://playvalorant.com/pt-br/news/dev/o-nascimento-do-ascent/): iterar restrições de design antes da arte.
- [Fracture](https://playvalorant.com/en-gb/news/dev/controlled-ruptures-making-valorant-s-fracture/): estudar identidade mecânica de mapa sem copiar layout.
- [Interface](https://playvalorant.com/pt-br/news/game-updates/previa-do-futuro-da-interface-do-valorant/): hierarquia e consistência.
- [Astra](https://playvalorant.com/pt-br/news/dev/astra-do-rascunho-a-ilustracao-principal/): direção visual e silhueta.
- [Clove](https://playvalorant.com/en-us/news/game-updates/clove-death-is-only-the-beginning/): conceito e personalidade antes de acabamento.
- [Processo de arte de equipamentos](https://playvalorant.com/pt-br/news/dev/o-processo-de-producao-e-idealizacao-das-skins-de-arma-de-valorant/): iterar apresentação visual, preservar legibilidade.
- [Performance](https://playvalorant.com/pt-br/news/dev/pergunte-ao-valorant-31-de-maio/): diagnosticar CPU/GPU e gargalos.
- [Indicadores de instabilidade](https://playvalorant.com/en-us/news/game-updates/valorant-game-and-network-instability-basics/): separar problemas de rede e renderização.

O estudo não substitui GDD, conceitos CV-C, decisões do autor e critérios de aceite. Referências são princípios, não assets. Nenhum trabalho de produção foi iniciado por este documento.
