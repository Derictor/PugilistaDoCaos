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
