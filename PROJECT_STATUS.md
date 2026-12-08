# Estado do projeto — PugilistaDoCaos

Data da revisão: 2026-12-08

## ANTES
Implementações locais de dojo, habilidades e recrutamento ausentes no GitHub, enquanto a pasta de jogo não tinha Git independente.

## AGORA
13 arquivos publicados na branch de checkpoint a partir de um clone próprio. 22 imagens e 19 XMLs examinados sem ausências de caminhos declarados.

## DEPOIS
Testar apresentação corporal de Helden e outros pugilistas no mapa, revisar estilos de postura; efeitos de combate seguem separados na interface de cartas.

## Regras permanentes
- Preservar saves; testar só em campanha descartável.
- Antes de editar: fazer inventário, conferir diferença com o checkpoint e guardar backup.
- Depois de editar: verificar XML, caminhos, modelos, imagens, conteúdo versionado e logs.
- Alterações de mapa 3D = repouso, movimento e reações; habilidades/som de combate = interface de cartas.
- Publicar mudanças em branches experimentais primeiro, nunca afirmar integração in-game sem teste real.
- Encerrar Thea 2 após os testes, deixando o executável fechado.


## Balanceamento dos eventos e cartas iniciais — 2026-12-08
### ANTES
Helden não tinha carta inicial registrada em info.txt; recrutamento por evento com 25% desde turno 15.
### AGORA (candidato)
Primeira carta TRAIT_CARD-PC_HELDEN_START (UnlockCost=6, UseCost=3, domínio Turbulência), vinculada ao subrace PC_HELDEN e arte existente PC_classe_punho. Evento aleatório com 16%, turno 15 preservado.
### DEPOIS
Conferir cartão/ícone/custo nos deuses Zorya, Svarog, Triglav e Mokosh; testar recrutamento em campanha descartável.


### Ajuste do custo de desbloqueio (conferência visual)
- God Points observados no perfil: 2. Helden passa a UnlockCost 1 e UseCost 3, domínio Turbulência. Chance de recrutamento 16%, a partir do turno 15.
- Teste da carta por Zorya ainda pendente.


### QA visual — seleção dos sete espaços e raridade (08/12/2026)
- Carregamento real até menu: 0 erros `[Error]`; 13 avisos conhecidos relacionados principalmente a filtros de `ItemCargo` vazios na reconstrução do cache e mensagens de eventos temporais. Log preservado em `auditoria/eventos_iniciais_20261208/GameLog_UI_FINAL_20261208.txt`.
- Nyia: cartas originais FCP de filhote apareceram com custo 2/3 e nome PT-BR; Sandman apareceu bloqueado até desbloqueio por 2 pontos, domínio Intelecto, com custo de uso 4. Cartas do Vampiro exibiram custo de uso 5.
- Svarog: a página 2 de cartas mostrou Yuri (Luz, uso 4, desbloqueio 2) e Helden (Turbulência, uso 3, desbloqueio 1), com disponibilidade condicionada ao gasto voluntário de Pontos Divinos.
- Observação de UX: seleção previamente preenchida com custos antigos mostrou 11/7 e Next bloqueado. Usar Auto-select recalculou para 7/7 e liberou Next; Svarog iniciou 0/7. Reavaliar auto-seleção na troca de deuses/perfis. Não alterar automaticamente o perfil/divindade.
- Não se iniciou campanha. Não se gastaram Pontos Divinos. Saves existentes não foram abertos. Jogo fechado após QA.
- Permanecem SEM TESTE: frequência empírica em turnos reais, chance por evento no gerador de mapas, eventual repetição no cooperativo, consumo/recompensa das escolhas. A filtragem de chances está verificada estaticamente e sem erro de carga, mas não comprova distribuição temporal de longo prazo.

## Checkpoint — seguranca de recrutamento unico (08/12/2026)
- ANTES: IsAvailable sem guarda de game, lock(game) sem null e entrega sem checagem explicita de ownerID.
- AGORA: null guards e verificacao da expedicao dona da recompensa, mantendo chance e turno original. Thea 2 inicializou ate o menu com zero erros e zero warnings; saiu normalmente.
- DEPOIS: testar em partidas descartaveis recrutamento unico, coop e caso de personagem escolhido na carta inicial que desaparece do grupo.
- Detalhes no arquivo AUDITORIA_RECRUTAMENTO_2026-12-08.md.
