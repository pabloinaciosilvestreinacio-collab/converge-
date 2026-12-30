# REA — laboratório de animação FPS (CONVERGE)

## Ferramentas e escopo
- REA oficial: https://github.com/morluto/rea, revisão local `8a51c8c95b5ddc9ae974801dd20e7fb214577e66` (clone de pesquisa separado de CONVERGE). O CLI oficial 7.1.0 foi instalado isoladamente, sem alterar configurações do Codex.
- REA é voltado à análise de software autorizado e evidências técnicas. Não usar contra executável, memória, rede, arquivos ou anticheat de VALORANT: https://www.riotgames.com/pt-br/terms-of-service-BR.
- Para referência de videogame, usar documentação publicada pela Riot e registros de vídeo enviados pelo usuário. Analisar apenas composição, leitura visual, ritmo e deformações; criar animações e modelos originais. Não copiar assets, rigs, código, animações ou sons proprietários.
- Os vídeos são analisados localmente com FFmpeg e inspeção visual. O REA oficial foi testado nos dois MP4 e retornou `unsupported_target`; não tem decodificador MP4. Para quadros, ferramenta complementar independente [rea-video](https://github.com/JuneYaooo/rea-video), revisão `fc2879f`, rodou localmente em modo `tiles`, sem áudio, VLM externo ou extração do cliente.
- A foto pessoal de referência permanece privada e não é incluída no repositório.

## Fontes primárias
- Riot: https://playvalorant.com/pt-br/news/dev/o-processo-de-producao-e-idealizacao-das-skins-de-arma-de-valorant/ — silhueta e ocupação coerentes da tela, revisão e iteração de arte.
- Riot: https://playvalorant.com/en-us/news/dev/breathing-life-into-elderflame/ — animação com intenção, leitura e retorno dos testes de jogadores.
- Riot: https://www.riotgames.com/en/portfolio-and-reel-suggestions — estudos, referências e múltiplos ângulos na avaliação da animação.
- Blender: https://docs.blender.org/manual/pt/4.1/sculpt_paint/weight_paint/usage.html — deformação de malha vinculada a ossos e pesos.

## Evidência observada
Dois vídeos compartilhados, aproximadamente 46,1 s e 13,6 s. Extração de quadros independentes, sem trilha de áudio. Em primeiro plano, o espaço central fica legível, os antebraços vêm das bordas inferiores, a silhueta é clara e os movimentos têm antecipação, pausa e assentamento. A foto de um controle remoto mostrou a importância de validar a mão inteira, não apenas a orientação da câmera.
- V13 rejeitada: toda a montagem se deslocava rigidamente e a pose não parecia integrada.
- V14 rejeitada: mudança de enquadramento não resolveu a deformação dos dedos.
- V15 em laboratório: estudo de mão sobre objeto neutro, polegar e demais dedos revisados, múltiplos renders; novas composições de arte ainda aguardam aprovação. Não há validação de contato físico ou integração de produção.

## Gate de revisão obrigatório
1. Validar cinco dígitos e deformação visual do rig em poses neutras, com vistas diferentes.
2. Separar animação de câmera, antebraço, punho e dedos; validar cada fase visual isoladamente.
3. Revisar silhueta em primeira pessoa e manter espaço central legível.
4. Conferir visualmente quadros inicial, intermediário, final, e a transição inteira. Rejeitar interpenetrações e deformações visíveis.
5. Comparar em vídeo com a própria versão anterior; manter malhas V12 aprovadas e identidade CONVERGE.
6. Não promover laboratório para produção por teste de importação apenas. Exigir aprovação artística do Pablo e validação de importação.
7. Codex segue pausado até autorização. Este documento é pesquisa, não ordem de iniciar produção.

## Execução verificada — 29/12/2026
REA 7.1.0, comando inspect-artifact, nove arquivos GLB próprios (três V12, três V13 e três perfis anatômicos neutros V4.2). Os nove declararam GLB 2, regiões consistente e cobertura completa da inspeção de contêiner; zero contradições de integridade. Os V12 são arte estática (0 animações, 0 skins); V13 contém animações e skins; os três perfis neutros têm 1 animação e 1 skin cada. O cabeçalho não demonstra qualidade da deformação nem contato visual. REA não decodifica a geometria ou os movimentos.

REA-Video: 23 quadros amostrados a cada 2 s no clipe A e 11 quadros a cada 1 s no clipe B, 34 imagens verificadas (excluindo abertura/final quando não há jogo). A é gravação de gameplay de VALORANT com composição vertical editada, B é demonstração visual de cosméticos com fundo escuro. A leitura mostra quadro central preservado, diferenciação de silhuetas, variações de pose e gesto secundário; alguns quadros são transições/efeitos, não estado de repouso. A compressão, o recorte e a montagem impedem inferir rig, keyframes e duração real das animações. Não copiar sequência, assets nem implementar uso real de armas. O próximo protótipo deve demonstrar anatomia neutra, poses e animações originais de apresentação, sem clipping aparente, validadas em close e em câmera FPS.

REA-Video foi utilizado para a extração visual, não para descompilar VALORANT. Nenhuma gravação ou foto pessoal foi publicada neste repositório.
