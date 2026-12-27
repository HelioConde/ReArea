# Re:Aria — GDD Mestre (Game Design Document)

**Versão:** 1.0 — consolidação de 27/12/2026  
**Plataforma:** Roblox | RPG de ação lateral 2D | PC, celular e controle  
**Estado:** documento mestre de design para revisão do proprietário; não é relatório de implementação.  
**Escopo:** primeiro mundo, Lia e Mira, sistemas de combate/progressão, interfaces, produção, segurança, testes e expansão.

> **Leia antes de alterar o jogo.** Este documento consolida decisões e ideias discutidas com o proprietário. Não autoriza compras, publicação da experiência, migração destrutiva, mudanças de visual aprovado ou adoção de propostas não aprovadas. Os documentos antigos permanecem como histórico; prevalece a decisão mais recente do proprietário. Em caso de dúvida importante, perguntar em vez de inventar. Como este repositório é público, não registrar chaves, dados pessoais, detalhes operacionais de segurança, métodos de exploração ou revelações reservadas que não sejam necessárias ao design público.

## 0. Como usar este GDD

- **DECIDIDO:** direção ou regra expressamente estabelecida pelo proprietário; respeitar.
- **RELATADO:** sistema observado em imagens ou informado em conversa. Confirmar na build e no código antes de declarar concluído.
- **PROPOSTA:** solução, número, nome ou comportamento a validar com proprietário/testes; não transformar em regra por conta própria.
- **FUTURO:** conteúdo fora do escopo inicial.
- **PENDENTE:** informação insuficiente, contraditória ou dependente de aprovação.

Os arquivos [DECISOES.md](DECISOES.md), [PROMPT-CONTINUAR.md](PROMPT-CONTINUAR.md), [ARVORE-V6.md](ARVORE-V6.md), [HABILIDADES.md](HABILIDADES.md), [COMBATE.md](COMBATE.md), [HISTORIA.md](HISTORIA.md), [TELAS.md](TELAS.md), [CONTRATO.md](CONTRATO.md) e [ESTUDIO.md](ESTUDIO.md) descrevem etapas anteriores do projeto. No estado GitHub consultado, vários ainda falam em uma personagem, um mapa com quatro salas, ausência de multiplayer, nomes provisórios e habilidades antigas. **Não utilizar esses dados como inventário da build atual.** Não remover histórico nem sobrescrever regras antigas em código sem verificar a integração.

O documento complementar [PESQUISA-MERCADO-2026-12-27.md](PESQUISA-MERCADO-2026-12-27.md) trata de mercado, descoberta, lançamento e métricas oficiais; este GDD trata do produto.

### 0.1. Resumo de decisões mais recentes

| Tema | Direção atual |
|---|---|
| Nome | Re:Aria (não “Aventura” como marca final). |
| Identidade | RPG de ação lateral, fantasia musical original, estética low poly de blocos e cunhas. |
| Escopo | Primeiro mundo com dez fases; Lia e Mira; cinco dificuldades; jogo solo e cooperativo. |
| Combate | Preservar fluidez, movimentação, esquiva e avisos apreciados pelos testes com amigos. |
| Árvore | Evoluir habilidades existentes com mini-história; combos e passivas com comportamento real; não trocar habilidade por outra sem coerência. |
| Progressão | Normal termina aproximadamente no nível 20; XP e missões por nível recomendado; sem teto diário artificial de evolução. |
| Equipamento | Três faixas base, níveis 1/10/20; armaduras iniciais simples; raridade cresce na forja. |
| Fases | A cada cinco fases, subchefe antes do chefe final (5 e 10 no primeiro mundo). |
| Revive | Apenas um revive; incentivar ajuda aos aliados. Definição operacional precisa a confirmar. |
| História | Opcional, em Crônicas, sem prêmio e desbloqueada com a campanha. |
| Monetização | Cosmética, sem venda de vantagem e sem aleatoriedade paga. |
| Público/dispositivo | A partir de aproximadamente 10 anos, celular é prioridade, controles também no PC e gamepad. |
| Segurança | Servidor confere ações e recompensas; configurações administrativas em ambiente seguro. |
| Expansão | Classes e mais personagens, mundo 2, raids grandes somente depois de validar o primeiro mundo. |

## 1. Visão do jogo

**Proposta:** um RPG de ação em fases laterais no qual personagens carismáticos têm poderes, estilos de combate e caminhos de evolução próprios. Vencer exige aprender o combate, não apenas aumentar números.

- Inspiração de gênero: RPGs de ação lateral clássicos, especialmente a experiência de fases, cooperação, combos e evolução de heróis da era Season 3 de Grand Chase. Não reconstruir o jogo, suas personagens, habilidades específicas, interfaces, sons, cenários, nomes ou assets. Interfaces e arte de Re:Aria têm identidade própria; referências são estudo funcional.
- Público alvo: iniciantes, crianças aproximadamente 10+, adolescentes, veteranos de RPGs de ação, grupos de amigos e colecionadores. Nenhuma mecânica de pressão para jogar diariamente ou pagar.
- Promessa: fácil de começar, difícil de dominar, agradável no controle e recompensador de aprender.
- Pilares: **domínio do herói**, **combate fluido**, **decisões de evolução**, **aventura cooperativa**, **desafios justos**, **identidade audiovisual**.
- Evitar: simulador de grind, pet que substitui jogador, jogo de luta 1x1, mundo aberto gigantesco, combate travado, excesso de menus, estatísticas decorativas, pay-to-win.

### 1.1. Loop central

Escolher personagem → acampamento → escolher fase/dificuldade → solo ou grupo → derrotar inimigos e superar salas → (quando aplicável) subchefe → chefe → resultado, XP, equipamentos, materiais e objetivos → melhorar personagem/equipamento/habilidades → avançar ou revisitar por um motivo legítimo.

A repetição é um recurso: praticar, melhorar nota, ajudar amigos, conquistar materiais e equipamentos. A progressão inédita precisa continuar sendo atraente. Não obrigar todos a completar cem partidas para liberar um próximo objetivo.

## 2. Direção artística e audiovisual

### 2.1. Personagens e modelos

**DECIDIDO:** estilo de bonecos low poly, blocos e cunhas, contorno preto grosso e olhos expressivos de anime (branco, íris, brilho nos dois). Proporção de cerca de 3,7 cabeças. Não mudar o visual aprovado da Lia. A Mira deve ser identificável mesmo em silhueta.

- Cor-assinatura na identidade, cabelo e olhos de cada personagem. Skins não devem trocar a cor natural do cabelo/olhos ou disfarçar a identidade.
- Lia: azul-petróleo/turquesa; dourado em detalhes pequenos; amarelo de alerta não deve virar sua cor dominante.
- Mira: violeta e azul-escuro, prata em pequenos detalhes; cabelo violeta; sem azul-petróleo/ciano como principal (cores da Lia) e sem vermelho nessa personagem.
- Fichas de aparência e peças reutilizáveis, cabelo separado do corpo, base de esqueleto compartilhável quando possível; preservar silhueta única. Transformações visuais e armas devem seguir a personagem.
- Equipamentos simples de construir no Roblox; peças em quantidade viável, com contorno e volumes legíveis à distância normal da câmera.
- A camada de visual não altera atributos; as cores da skin podem ser próprias, mas a assinatura da personagem permanece reconhecível.
- Não recriar artes de referência de terceiros. Usar somente modelos, texturas, efeitos, ícones e músicas originais ou devidamente autorizados.
- Comparações de modelo: frente, lado, costas, close dos olhos, pose de combate e vista em escala de jogo/celular. Para mudanças de corpo da Lia, mostrar sem armadura conforme regra de revisão antiga ainda válida. Aprovação do proprietário antes de substituir arte consolidada.

### 2.2. Cenários

A câmera é lateral o tempo todo, inclusive acampamento e combate; não trocar por câmera livre 3D. Parallax com planos distintos. Regra de referência anterior: fundo 0%, planos distantes ~15%, médio ~40%, próximo ~70%, palco 100%, primeiro plano ~140–170%; números de referência artística, podem ser ajustados sem bloquear leitura.

- Plataformas e chão distinguem-se do fundo; mostrar espaços alcançáveis.
- Cada fase e arena final têm silhueta, paleta e motivo próprios. Reutilização inteligente de peças não implica copiar a mesma arena.
- Contraste especial para os inimigos da mesma cor do mapa (colmeia, árvores, cristais, jardim, ruínas e fenda).
- Objetos frontais nunca escondem personagem, inimigos, alertas, projéteis, notas ou controles.
- Luz, sombra, partículas e profundidade melhoram leitura; não são exigências para o simulador parecer a build final.

### 2.3. Música e áudio

**DECIDIDO:** tema de abertura original, memorável, com emoção, mistério e aventura; energia de rock/pop coreano e anime como gênero, **não copiar melodias, hooks, letra, instrumentação distintiva ou arranjos reconhecíveis** de músicas existentes. Letra em português. Início muito calmo e misterioso, piano/ambiência discreta e voz suave até o refrão, crescimento gradual e refrão marcante; não acelerar a introdução. A letra já aprovada pelo proprietário não está reproduzida neste GDD; recuperar o texto autorizado antes de mudar.

- Produção de músicas pelo ElevenLabs quando escolhida pelo proprietário; guardar versões autorizadas e confirmar permissões de uso e publicação.
- Dez fases com trilhas próprias instrumentais, sem voz; cada uma deve combinar com o cenário, sem repetir simplesmente a mesma faixa. Pode haver transição para chefe e variações originais quando apropriado.
- Sinais sonoros ajudam a confirmar flechas, notas, mana, combos, esquiva, impactos, ameaça, início e vitória. O jogador não pode depender de ouvir para esquivar.
- Música do lobby/prólogo e trilha de luta ajustáveis separadamente de efeitos. Controles de volume, redução de tremor e efeitos visuais.
- Não publicar arquivos de terceiros nem incluir material de referência protegido no repositório. Registrar autoria, licença e proveniência dos arquivos usados.

## 3. Mundo, história e Crônicas de Aria

**DECIDIDO:** história opcional. Acessível por botão próprio, não interrompe repetidamente a partida, não oferece XP, item ou outra vantagem por ler. O jogador interessado consulta quando quiser; o desinteressado não é penalizado.

### 3.1. Fatos conhecidos

- Lia cresceu na cidade dos elfos que amam música. Durante uma caçada, ficou sem flechas. Ao puxar a corda vazia, a vibração virou uma flecha sonora. Ela descobriu a bênção de uma deusa da música.
- Na cidade dos elfos, Lia é atualmente a única que usa esse poder.
- A razão que o proprietário deu para a jornada é descobrir a origem da mana e dos monstros selvagens.
- Existe excesso de mana relacionado à alteração dos monstros; não inventar explicações adicionais.
- Mira, Guardiã do Contrapeso, controla a gravidade, cresceu perto das montanhas e tem personalidade reservada, determinada, protetora e melancólica. Está ligada ao desequilíbrio que a aventura procura resolver. A versão corrompida participa do confronto final do primeiro mundo. A revelação deve ocorrer no momento planejado pelo proprietário.
- Revelações de origem do mundo e deuses reservadas para a narrativa; não antecipar em divulgação nem completar lacunas por conta própria. O nome da deusa da Lia permanece pendente.

**Questões narrativas pendentes de resposta do proprietário:** o que Lia descobre precisamente nas fases 1–4 e 5–8? Uma definição infantil de mana em uma frase? Qual mecanismo liberta Mira após a vitória final? O que as vitórias antes da Lendária representam na história? Nome canônico do subchefe 10? Qual fato pode ser revelado em cada capítulo? Não concluir nem escrever como fato sem aprovação.

### 3.2. Sistema de Crônicas

- Título: Crônicas de Aria.
- Categorias das pranchas: Capítulos, Biografias, Monstros e Chefes; memórias podem integrar uma categoria conforme o arquivo canônico. Confirmar organização final.
- Regra de página: no máximo 270 caracteres (pedido do proprietário: “270 letras”); contar espaços/pontuação na validação até ele definir outra convenção.
- Estados: novo, lido, bloqueado. Bloqueados mostram o requisito de desbloqueio, sem título/arte que revele a surpresa. Estado de leitura não interfere no progresso.
- Páginas com imagem/cena original do jogo, texto grande, boa legibilidade, anterior/próxima e fechar. Marcar lido ao fim; nenhum prêmio.
- Textos a partir de ~10 anos: frases claras, linguagem simples, ritmo e interesse; reescrever usando apenas fatos autorizados. Não utilizar frases exemplificativas do simulador como texto canônico.
- Desbloqueio conforme vitória de fases; biografia e memória não antecipam personagem ou identidade do chefe final; tabela final capítulo → fase → dificuldade → informação precisa ser revisada.
- Registros de monstros distinguem forma, comportamento e fatos conhecidos; sem origem inventada. Revisão de texto por capítulo/biografia/memória com nota, motivo, contradições, repetições e spoilers. Se a nota for abaixo de 9, propor versão melhorada sem criar fatos.
- Antes da implementação de texto final, recuperar o arquivo original aprovado. Este GDD não substitui esse manuscrito.

## 4. Personagens jogáveis

### 4.1. Lia — Arqueira do Eco

**DECIDIDO:** arqueira élfica cujo arco é instrumento, produz flechas sonoras e notas nos inimigos. Tem identidade de alcance, cadência e técnica. Seu poder próximo não deve ser mais eficiente que o ataque da arquétipa de longe em qualquer situação.

**Ataque e combate base (relatado):** tiros sequenciais, ataque aéreo, esquiva, ataque de proximidade/chute, interação com notas. Chute é defesa/afastamento situacional, não ataque de spam. O servidor limita cadência e valida estado/recuperação; testar que repetição rápida não causa dano ilimitado. Não publicar detalhes reproduzíveis do bug antigo.

| Habilidade base | Mana | Função preservada |
|---|---:|---|
| Refrão | 1 barra | Fazer a ressonância dos acertos anteriores tocar novamente/estourar as notas. |
| Vai e Volta | 2 barras | Onda sonora de ida e volta que interage com as notas e seu posicionamento. Trazer as notas, não arrastar monstros como efeito base. |
| Coro (nome a confirmar com a build) | 3 barras | Explorar ondas/ressonâncias ou a interação das notas em múltiplos alvos; certas versões tiveram outro comportamento, reconfirmar a implementação atual. |

O histórico da árvore tinha Diapasão/Tambor e Solo/Orquestra em algumas afinidades. **Diretriz atual supera essa troca automática de habilidades:** novas armas/instrumentos como Tambor ficam para classes futuras; evolução agora mantém o poder-base reconhecível. Não renomear arbitrariamente a habilidade base e não apagar implementações antigas antes de migration plan/teste.

**Notas:** são a assinatura. Acertos adicionam marcas visíveis; limite e decaimento variam conforme regras validadas. A árvore anterior tinha valores de 5, 8/2 e 3 por afinidade, que devem ser tratados como configuração histórica/relatada, não como valores novos irrevogáveis. O combate precisa ter novas maneiras de estourar notas além das habilidades 1 e 3 e não depender só de adicioná-las. Garantir diferenciação de alvos e de notas em coop.

### 4.2. Mira — Guardiã do Contrapeso

**DECIDIDO:** maga da gravidade, ataques comuns mais lentos que os da Lia; maior impacto nas habilidades e utilidade de controlar espaço (prender, puxar e empurrar). Não transformá-la em uma arqueira roxa. O orbe gravitacional e rochas/cristais em órbita são sua linguagem visual; sem arco.

- Visual: jovem adulta, manto assimétrico, roupa fechada de guardiã das montanhas, paleta violeta/azul-escuro e prata discreta. Variação corrompida preserva olhos, cabelo, silhueta e identidade, acrescentando cristais, fissuras de energia e forma sombria sem gore.
- Ataque comum de longe: arremessa uma rocha gravitacional, com animação/preparação e recuperação mais lentas que a Lia.
- Ataque comum muito perto: impulso de gravidade no lugar da rocha, com efeito e alcance próprios. A transição deve ficar clara, sem alternância injusta na fronteira de distância. Cadência, dano e alcance precisam de teste.
- O projétil arremessado deve ter escala menor/legível, proporcional ao corpo. A esfera na mão é um elemento distinto da rocha em voo; não diminuir identidade do orbe por confundir os dois.
- Sugestão de marca “Peso”, até cinco, apareceu em proposta anterior; **PENDENTE** de validação, não tratar como mecânica aprovada sem ler a build.

Nomes observados na árvore atual (com afinidades Leveza/Densidade):

| Habilidade | Mana | Direção funcional |
|---|---:|---|
| **Repulsão** | 1 barra | Ataque de controle de curta/meia distância que empurra ou desloca; preservar utilidade ofensiva/defensiva. |
| **Ruptura** | 2 barras | Ataque forte em área. É requisito do proprietário que a segunda habilidade realmente acerte bem em área. Definir geometria/duração pelo protótipo. |
| **Singularidade** | 3 barras | Pico de controle e dano gravitacional, concentração/atração e liberação de energia de forma original e legível. |

Não substituir Ruptura pela proposta antiga de “Órbita que dura 8 s” automaticamente. Uma órbita poderia ser evolução contextual se aprovada. A proposta de Claude com Peso, Pulso, Órbita e Singularidade é histórica; a pessoa pediu expressamente que não fosse usada integralmente.

**Contra chefes:** efeito de deslocamento tem limites justos, sem invalidar o controle da maga; usar benefício alternativo aprovado (ex.: pressão, janela de vulnerabilidade ou dano) quando o chefe for resistente. Numerário e estados devem ser balanceados com a Lia.

### 4.3. Mira como chefe final

- Versão poderosa, corrompida, com o mesmo rosto, cabelo e identidade, manto escuro, rochas e cristais em órbita.
- Domínio gravitacional em área, zonas que impedem pulo temporariamente, empurrões, atração, controle de plataforma e pressões diferenciadas de uma chefe comum.
- **Propostas a testar:** alternar zona de peso e leveza; zona que encurta o pulo; atração para um centro com janela de fuga; repulsão previsível; área de ruptura com sinal e espaço de segurança; novas combinações em dificuldades elevadas. Não estabelecer tempos/dano sem testes.
- Ataques telegrafados, limites de duração, cobertura de posições altas, tempo de reação e saída sempre possível. Não usar gravidade para travar controles indefinidamente nem sobrepor golpes impossíveis de responder. A esquiva fluida deve continuar útil.
- A força da chefe vem de repertório, leitura e execução, não apenas HP. Em dificuldades altas, combinar mecânicas verificadas com desafio no celular.
- A Mira jogável é desbloqueada ao vencer Coração da Ruptura (fase 10) na Lendária, conforme tela relatada. As derrotas e libertação na narrativa antes/depois dessa dificuldade precisam de resposta do proprietário. Não dar o desbloqueio antecipadamente por comprar item.
- O corpo antigo do chefe 10 foi indicado como subchefe na imagem comparativa; não confundir com o corpo aprovado da Mira. Nome, lore, golpes e escala do subchefe ainda dependem de confirmação.

## 5. Árvore de talentos — filosofia atual

**DECIDIDO:** a árvore é uma progressão de aprendizado, não uma lista de magias aleatórias. Habilidades, combos e passivas derivam do estilo e da história do herói. Não criar instrumentos novos só para preencher nós; sistema de classes virá depois.

### 5.1. Estrutura e regras

- Três abas: Habilidades, Combos, Passivas. Habilidades/passivas: duas linhas; combos: três (superior/central/inferior), conexões diagonais conforme interface recente.
- Imagens mostram marcos 1, 9, 16 e 22 para nós. Confirmar regra vigente de pré-requisito, pontos, custo, limites e composições no código; o documento antigo ARVORE-V6 (12 de 32, caminho nível 4, troca de instrumentos) não é a especificação atual.
- A linha de habilidades com mais escolhas define afinidade, com efeito de classe. Lia: Solista/Regente no protótipo; Mira: Leveza/Densidade. Não inventar comportamento no empate; tratar como PENDENTE até confirmação.
- Três composições foram exibidas na interface. Redefinição gratuita e confirmação antes de devolver pontos (relatado); deixar claro o que muda só na composição ativa. Não consumir pontos inexistentes, não equipar talento bloqueado; validar no servidor.
- Cada ponto deve mudar algo perceptível, técnica, estratégia ou interação. Aumento numérico pode complementar comportamento, não ser o conteúdo principal da árvore.
- Progressão real evita “escolha errada” generalizada; caminhos têm utilidades diferentes com orçamento equilibrado. Nenhuma build única deve ser sempre melhor em solo, chefe e coop.
- Manter talentos antigos e dados de jogadores em segurança durante transição de versão; não apagar sem proposta autorizada.
- Cada nó deve permitir prévia curta em mini luta e descrição clara: ação original → resultado novo. Não exigir vídeo externo.
- Todas as habilidades devem funcionar no toque: nenhum combo obrigatório inacessível a um jogador mobile.

### 5.2. Modelo obrigatório para cada talento

| Campo | Conteúdo |
|---|---|
| Identidade | Personagem, habilidade/combos/passiva de origem, ramo e etapa. |
| História curta | Problema percebido pelo personagem, treino/experiência e descoberta. Narrativa em primeira pessoa preferencialmente; fatos canônicos só com aprovação. |
| Alteração | O que realmente muda no combate em comparação com a etapa anterior. |
| Entrada | Comando, contexto e condição; alternativa mobile/controle. |
| Interação | Nota/Peso se aplicável; inimigo no ar, solo, grupo e chefe; sinergias e limites. |
| Visual/áudio | Como reconhecer o golpe e a transformação. |
| Balanceamento | Custo/recarga/alcance/dano definidos por testes; nenhum valor inventado como aprovado. |
| Teste | Cenário em que brilha, cenário onde tem limite, regressão e prévia. |
| Status | Proposta, aprovado para protótipo ou aprovado para implementação. |

### 5.3. Exemplos do proprietário — preservar conceito, não congelar números

O dono deu os seguintes exemplos, não uma tabela final de todos os nós.

**Vai e Volta — divisão da onda (exemplo de ramo superior):**  
“Meu Vai e Volta não era suficiente para enfrentar os monstros. Depois de muito treino, consegui concentrar as notas e dividi-las em duas.”

Efeito proposto pelo proprietário: notas menores, uma vai para frente e outra para cima; ambas retornam no trajeto correspondente. Precisa visualizar as duas trajetórias, manter poder-base reconhecível, testar uso em plataformas, notas e alvos no chão/ar.

**Vai e Volta — descoberta elemental (exemplo de ramo inferior):**  
“Durante uma tempestade, minhas mãos começaram a ficar dormentes ao tocar o instrumento. Percebi que minhas notas carregavam a energia do relâmpago.”

Efeito: a volta do poder deixa o inimigo eletrizado. Outras evoluções poderiam alterar elemento (fogo, gelo etc.), seguindo uma sequência coerente de treinamento. Elementos/efeitos são exemplos, não fatos canônicos nem árvore final. Preservar identidade turquesa da Lia e deixar efeito elemental legível sem trocar cor-assinatura do cabelo.

**Vai e Volta — defesa (exemplo alternativo de evolução):**  
“Percebi que não era boa em me defender quando os monstros me cercavam. Treinei até conseguir manter a minha onda girando ao meu redor.”

Efeito: onda passa a orbitar a jogadora por X segundos, atingindo quem se aproxima. O X foi deixado em aberto; teste dano, duração, zona de proteção e como equilibrar com versão ofensiva.

Esses exemplos devem orientar **toda a árvore**, não virar uma obrigação de criar exatamente os três no mesmo ramo. As mini-histórias de treino podem ser propostas dentro da coerência da personagem; não inventar deuses, relações ou acontecimentos centrais do mundo. Separar material narrativo de habilidade da Crônica canônica até aprovação.

### 5.4. Combos

**Problema relatado:** a maioria dos nós da árvore de combos apenas adiciona notas. A proposta atual exige novos movimentos e maneiras de detonar/interagir com notas.

- Durante uma sequência, usar direcional superior pode lançar/alvejar o inimigo para o ar; direcional duplo para frente pode gerar finalização que derruba; ramificações lateral/baixo/neutro devem ter função própria. São referências funcionais de gênero e exemplos do proprietário; implementar com animações, timings, nomes e efeitos originais.
- Encadear a sequência de ataque normal com finalização, movimento, ataque aéreo e especial; respeitar recuperação, custos e estados, sem spam.
- Pensar em jogo aéreo, controle de multidão e sequência contra um alvo. Evitar combos infinitos, bloqueio permanente e exigência de inputs que o celular não reproduz.
- Lia: finalizações com flechas sonoras e notas, detonar/comprimir/transferir/responder a notas conforme habilidade evoluída. O chute mantém uma função situacional.
- Mira: combos autorais mais deliberados, impulso gravitacional, rocha que pode seguir um alvo deslocado, prender/soltar/empurrar e combinar controle com área. Exemplos a prototipar, não confirmados.
- A afinidade não deve fazer todos os combos virarem o mesmo efeito.

### 5.5. Passivas

Passivas devem alterar comportamento sem criar um herói diferente: efeito de uma esquiva bem executada, reação a acertos sequenciais, domínio de distância, defesa em situação de risco, relação entre ataques e habilidade. Usar minihistória de aprendizado. Não transformar todas em +% de dano, mana ou vida. Passivas de proteção não devem incentivar cair ou receber golpes voluntariamente de forma explorável.

**PENDÊNCIA principal:** catálogo final de nós da Lia e da Mira, histórias completas, valores, nomes, conexão e prévias. O proprietário aprovou a filosofia; não aprovou automaticamente um catálogo novo inteiro. Elaborar fichas em rodada separada, testar e solicitar revisão antes de implementar.

## 6. Combate, controles e dificuldade

### 6.1. Base validada pelo proprietário

Preservar o que os testes com amigos consideraram agradável: combate fluido, movimentação no mapa, esquiva, avisos de ataques e resposta geral. Não retirar esquiva nem deixá-la lenta para solucionar dificuldade baixa.

- Controle PC, toque e gamepad; botões reconfiguráveis quando cabível. Configuração histórica inclui direções, atacar, pular, esquivar/correr, três habilidades; respeitar mapeamento atual da build, não mudar atalhos só porque contratos antigos mencionam outras teclas.
- Em celular, área de toque mínima 44 px, HUD sem sobreposição da barra nativa do Roblox, botões não ocultam ameaças, ação de proximidade/alcance compreensível.
- Ritmo da música não exige apertar no compasso. Ações retornam feedback visual/sonoro, inclusive em modo silencioso.
- Legibilidade de telegráficos, dano e estados: alerta antes do golpe, contra-ação, recuperação; nenhum dano de proximidade invisível/inevitável.
- Uma mana dividida em três barras para três habilidades, vida e nível claramente identificáveis; o servidor valida custos, recargas e estados.
- Controle de multidão com duração e resistência; não permitir perma-stun nem reduzir todos os chefes a sacos de pancada.

### 6.2. Monstros comuns e elite

A cada fase, dois tipos de monstros próprios (de perto e de longe) e um chefe, conforme pranchas. Subchefes adicionais nas fases múltiplas de cinco.

**DECIDIDO:** utilizar modificadores especiais de monstros nos modos mais difíceis; não sobrecarregar a primeira campanha Normal. Nome “Ressonâncias” é sugestão, não denominação fechada.

| Modificador proposto | Comportamento e contrajogo |
|---|---|
| Superarmadura | Aguenta interrupções temporariamente; sinal visual e janela após terminar. |
| Resistência a queda | Reduz efeito de derrubar; outros combos continuam possíveis. |
| Resistência a deslocamento | Reduz empurrão/atração; não anular todo o kit da Mira. |
| Regeneração | Recuperação condicionada, com forma de interromper ou superar. |
| Escudo/resistência temporária | Proteção antes de desafio específico; indicar estado e como contornar. |
| Variação de ataque | Ataque adicional com telegrafia e saída real. |

Estes são exemplos, não catálogo fechado. Níveis superiores podem combinar efeitos dentro de um orçamento; evitar combinações sem solução, resistência absoluta a um personagem, repetição previsível e inflação pura de HP. Diferenciar monstros por silhueta, ícone e efeito sem depender só de cor. Mensagem curta em português simples.

### 6.3. Chefes

- Aumentar desafio com inteligência e repertório: ataques a distâncias e alturas diferentes, mudanças de fase, pressão de posição, pausas legíveis, contra-ação. Não simplesmente multiplicar HP ou dano.
- O chefe precisa oferecer ameaça em aproximação e alcançar áreas normais de luta sem criar contato inevitável. Resolver posições seguras que permitem vitória passiva. Verificar com e sem pet e em todas as plataformas; contato com chefe deve ter aviso/limite de dano justo.
- A dificuldade Superior não deve ser vencida trivialmente apenas com equipamento inicial. Combate Normal é acessível e ensina, Lendária exige evolução e domínio.
- Meta de teste: jogador dedicado com equipamento recomendado e árvore funcional encontra desafio proporcional; a pessoa de equipamento básico, sem talentos, não domina toda dificuldade pela vulnerabilidade de IA. Não exigir perda garantida a quem tem habilidade superior.
- Início e derrota com animação, foco no chefe e impacto visual sem longas interrupções. Repetir a fase rapidamente com opção voluntária.

### 6.4. Revive e coop

**DECIDIDO:** há apenas um revive disponível; o objetivo é incentivar prudência e a recuperação de aliados. Definir com o proprietário se é um por jogador/partida, por grupo ou auto-revive específico; esclarecer interação com revive de aliado, tempo de ajuda, derrota total e solo. Não introduzir revives pagos, reset por troca de aparelho ou consumo ambíguo.

Proposta de implementação a validar: indicador “REVIVE” e estado disponível/consumido, recuperação cooperativa com ação legível e risco justo, nenhuma restauração de recurso por bug; servidor valida transições. Não confundir vida extra com revive de aliado.

## 7. Campanha e fases

### 7.1. Primeiro mundo

**DECIDIDO:** dez fases; nível recomendado crescente; Normal termina perto do nível 20. Relatos indicam cinco salas por fase, uma delas final. Confirmar distribuição exata de salas e confrontos na build. A cada cinco fases, inserir subchefe antes do chefe final. Não trocar chefe normal por subchefe; ambos precisam aparecer em sequência clara.

| # | Nome confirmado nas telas ou descrição | Identidade / inimigos | Chefe |
|---:|---|---|---|
| 1 | Bosque dos Slimes | Floresta inicial; slime azul e roxo | Rei das Gelecas |
| 2 | Refúgio dos Guaxinins | Floresta outonal; guaxinins de perto e longe | Guaxinim chefe (nome oficial a verificar) |
| 3 | Nome a confirmar | Bosque de cogumelos, variantes rosa/roxa | Cogumelo grande (nome a verificar) |
| 4 | Colmeia Silvestre | Colmeia âmbar; Inseto âmbar e Inseto azul | Matriarca da Colmeia |
| 5 | Nome a confirmar | Floresta das árvores; criaturas de madeira | Chefe arbóreo e **subchefe** (nomes a verificar) |
| 6 | Gruta dos Cristais | Golem âmbar e Golem azul | Colosso Prismático |
| 7 | Nome a confirmar | Ambiente de ruína/frio, criaturas flutuantes | Chefe de chifres (descrição visual, nome a verificar) |
| 8 | Nome a confirmar | Jardim/flora, monstros vegetais | Chefe flor (nome a verificar) |
| 9 | Santuário Partido (requisito exibido para fase 10) | Ruínas violetas, guardiões | Chefe guardião (nome a verificar) |
| 10 | Coração da Ruptura | Fenda violeta e gravidade; ecos violetas e outra variante a confirmar | **Subchefe** antes de Mira corrompida |

Não presumir nomes com base em ilustrações. Capturar lista real de módulos de fases antes de completar os campos. O corpo do chefe 10 exibido em algumas pranchas antigas não é o corpo final da Mira. Subchefe 5 precisa de design aprovado; subchefe 10 usa a referência antiga indicada, escala e nome precisam de revisão.

### 7.2. Dificuldades

Ordem: **Normal → Difícil → Perigosa → Heroica → Lendária**. “Muito difícil” em conversa foi exemplo informal para a dificuldade posterior a Difícil; confirmar mapeamento final antes de publicar.

- Dificuldades devem ter faixas de nível, raridade de equipamento e requisito de domínio coerentes, em vez de recompensas multiplicadas para os mesmos inimigos.
- Proposta debatida: exigir conclusão do mundo anterior para abrir a dificuldade seguinte; preservar desbloqueios já existentes. Alternativa: desbloqueio progressivo por fase + recomendação de nível e objetivos, desde que não permita atalho dominante. **Fórmula final de desbloqueio é PENDENTE**, não impor replay integral sem validar.
- Dificuldade não pode ser uma maneira de pular progressão por XP fácil. Pode ser um desafio escolhido, com ganhos proporcionais ao risco e metas. Nunca vender desbloqueio.
- Vencer fase 10 na Lendária libera Mira conforme fluxo conhecido.
- Não forçar uso de um único equipamento ou build. Recomendações devem fazer sentido e o jogador tecnicamente bom pode vencer antes do recomendado sem receber XP indevido.

### 7.3. Tabela ilustrativa de níveis recomendados para validar

Baseada nos exemplos expressos: Normal fase 1 nível 1, fase 2 nível 2–3, fase 3 nível 4–5; Difícil fase 1 nível 4–5; nível 9–10 para a dificuldade seguinte. Extrapolação **PROPOSTA**, não tabela confirmada: somar 2 por etapa nas dificuldades superiores e usar incremento normal de 2 a partir da fase 2. A vitória da fase 5 aproxima o jogador do nível 10; a fase 10 aproxima do 20.

| Fase | Normal | Difícil | Perigosa | Heroica | Lendária |
|---:|---|---|---|---|---|
| 1 | 1 | 4–5 | 9–10 | 14–15 | 19–20 |
| 2 | 2–3 | 6–7 | 11–12 | 16–17 | 21–22 |
| 3 | 4–5 | 8–9 | 13–14 | 18–19 | 23–24 |
| 4 | 6–7 | 10–11 | 15–16 | 20–21 | 25–26 |
| 5 | 8–9 | 12–13 | 17–18 | 22–23 | 27–28 |
| 6 | 10–11 | 14–15 | 19–20 | 24–25 | 29–30 |
| 7 | 12–13 | 16–17 | 21–22 | 26–27 | 31–32 |
| 8 | 14–15 | 18–19 | 23–24 | 28–29 | 33–34 |
| 9 | 16–17 | 20–21 | 25–26 | 30–31 | 35–36 |
| 10 | 18–19 | 22–23 | 27–28 | 32–33 | 37–38 |

Nível recomendado não é necessariamente bloqueio. Testar acesso a equipamento nv20 antes da luta final da fase 10, pois a ideia é o equipamento recomendado já ser obtido antes da vitória. Pode requerer loot em salas/objetivos acessíveis durante a fase final ou outro seeding aprovado; não deixar uma contradição de “só recebe o item depois de precisar dele”. A tabela não fixa atributos e não institui limite de nível.

## 8. XP, missões e progressão

### 8.1. Princípios decididos

- Diminuir XP obtido em relação ao balanceamento que foi relatado como acelerado. **Remover o limite artificial de 15 níveis/dia**. Não substituir por teto escondido ou punição por tempo jogado.
- Histórico de intenção: jogador comum ~10 níveis, dedicado ~15–20 por dia na faixa inicial. É uma direção de ritmo, não promessa fixa eterna e nunca obrigação. O nível 20 ao terminar Normal passou a orientar a curva. Precisa estimar horas por coorte e dificuldade, inclusive pausas; não forçar um número de horas.
- Missões principais dão motivo para avançar e, quando adequado, repetir uma fase no Normal para alcançar nível/objetivo. Não premiar quem pula indevidamente requisitos planejados; não punir jogo legítimo em cooperação ou habilidade além da média.
- A maior parte do XP de avanço deve vir de missões/objetivos, não de monstros comuns. Repetir fase dá XP e recompensas proporcionais, mas não deve competir injustamente com conteúdo de progressão inédito.
- Não criar missões diárias compulsórias, punições por faltar ou recompensas de pagamento por nível.

### 8.2. Modelo proposto de cálculo

Definir curva cumulativa de XP C(n) para alcançar o nível n. Incremento de um nível = C(n+1) − C(n). Para cada fase f e dificuldade d, definir nível recomendado inicial e alvo ao completar. O orçamento de XP de progressão de primeira conclusão pode partir do intervalo de C(alvo) − C(início), ajustado pelo resultado de playtest e conteúdo realmente executado. A missão dá a parte principal, incluindo condição legítima de progresso. Separar XP repetível da primeira conquista.

A proposta anterior de distribuição 65% missões/20% conclusão/10% chefe/5% monstros é apenas referência de simulação. Não assumir que repetir rende automaticamente 21% para qualquer fase: deduplicar objetivos, separar recompensas repetíveis e ajustar o ganho de forma contínua. Testar missões parciais, retomada, grupo, queda de conexão e disputa de objetivos.

**Validação:** simular e medir progressão de fase 1 a 10 sem comandos de admin; comparar jogadores iniciantes, comuns e dedicados em níveis equivalentes; registrar XP/min, tempo para nível, missões concluídas, primeira vitória, repetição, abandono, percentis de vitória e equipamento. Propostas de ajuste precisam mostrar antes/depois, não só substituir constantes.

### 8.3. Missões

- Objetivos ligados à fase/dificuldade/progresso real: derrotar tipo de monstro, chefe, completar objetivo de avanço, dominar um requisito pertinente. Não gerar missões inúteis só para aumentar tempo.
- Definir requisito visível e recompensa antes de iniciar. Se estiver acima/abaixo de uma faixa de elegibilidade por design, explicar claramente sem confundir com trapaça. Não invalidar silenciosamente um jogador legítimo.
- Missão pronta tem estado textual e ícone; coletar recompensa de modo idempotente. Exibir percentual/contagem de progresso e XP.
- Não exigir leitura das Crônicas para ganhar XP.
- Desafios opcionais podem motivar habilidades e notas altas, sem obrigar todo jogador a atingir SS. Ajustar recompensas para que avançar seja significativo.
- Relato de teste anterior indicou rota inicial de dificuldade alta dominante, medição aproximada de poucos robôs; não assumir que ela ainda existe após rebalanceamento. Registrar testes de regressão privados, sem detalhar exploração publicamente.

## 9. Equipamento, inventário, armaduras e forja

### 9.1. Níveis e raridades

**DECIDIDO:** equipamentos base de nível **1, 10 e 20**, em vez de variações por cada nível da fase. Proposta de zona de drop: fases 1–4 nv1; a partir da fase 5 até antes da 10, nv10; fase 10 nv20, com cuidado para não exigir o item depois que a luta necessária já ocorreu. Normal final recomendado perto de nível 20 com equipamento nv20 Comum; dificuldades mais altas incentivam melhoria de raridade.

- Raridades: Comum, Incomum, Raro, Épico, Lendário.
- Forja evolui raridade e atributos de uma peça específica; o nível base não deve subir aleatoriamente com a evolução. Confirmar se regra de nível é estritamente a proposta já discutida antes de migrar dados.
- Conjuntos de progressão sugeridos: Aprendiz (nv1, básico), Explorador (nv10, elaborado), Guardião/Guardiã (nv20, avançado). Nomes/imagens finais dependem de aprovação.
- Equipamento inicial usa geometria simples, sem coroa/ornamentos complexos; visual “forte” é conquistado. Os conjuntos gratuitos também são bonitos.
- O mesmo conjunto pode adaptar-se aos personagens por paleta, sem trocar cabelo ou arma de assinatura. Nenhum conjunto pode transformar Mira em arqueira; ícones de arma por personagem devem refletir o tipo certo.
- Sete peças de referência: cabeça/elmo, torso, pernas, mãos/luvas, pés/botas, capa e arma. Espaços de acessórios vistos: cabeça, máscara/colar ou equivalente, costas; confirmar nomenclatura e slots reais. Preencher lacunas com arte aprovada, não inventar slots aleatórios.
- Não inventar bônus de conjunto, drop lendário direto, nível mínimo, material ou preço como regra final. Tabela por fase/raridade e fórmulas de atributos ainda precisam de balanceamento.

### 9.2. Inventário e visual

- Mostrar ícone, raridade escrita/cor, nível, atributos, origem, equipado e comparação ao atual. E significa equipado; cor nunca é único indicador. Capacidade 60 apareceu nas telas; confirmar regra.
- Seleção por instância de item, não apenas por tipo ou maior raridade. Jogador escolhe qual cópia equipar/evoluir; o sistema “Equipar melhor” deve explicar sua comparação e respeitar a build quando possível.
- Separar equipamento funcional de camada visual. Todas as peças estéticas adquiridas conforme regra autorizada podem ser usadas/mescladas sem mudar força; aparência de conjunto, arma, efeitos e acessórios; experimentar e desfazer; “Em uso”, “Guardado”, “Experimentando” e “Ainda não salvo” consistentes.
- Paginação, filtros, estados vazios e teste com lista cheia, usando dados fictícios apenas para teste. Não usar esses itens como produtos reais.
- Preservar identidade da Lia e Mira e corpo aprovado. Visual pago não substitui evolução grátis.

### 9.3. Forja de peças

- Criação de peça, seleção individual e evolução de raridade; atribuição escolhida e custo em materiais/moedas, com prévia antes/depois.
- Custo, saldo, material necessário e origem devem ser claros. Notação ex.: “Tem 20 • custa 6” em vez de 20/6 ambíguo.
- **Correção requisitada:** item mais baixo/recém obtido continua disponível para evolução mesmo se existe um lendário do mesmo tipo. Mostrar todas as instâncias elegíveis (ou filtros que não as excluam silenciosamente).
- Confirmar operação que gasta material; não consumir peça protegida/equipada sem regra/autorização. Não duplicar itens. Alteração de saldo e criação/evolução são uma operação consistente e persistida.
- Apresentar falta de recurso, item não possuído, estado máximo e sucesso de modo legível. Nem “Equipar melhor” nem forja podem alterar a camada cosmética sem intenção.
- **Migração de equipamentos antigos:** nenhuma conversão automática/destrutiva até aprovação, plano de mapeamento de níveis/raridades e teste em cópia dos dados. Não retirar conquistas legitimamente obtidas.

## 10. Mascotes

**DECIDIDO:** mascotes são companheiros que ajudam, não combatem a missão inteira pelo jogador. Dez mascotes ligados às fases no escopo inicial. Um mascote acompanha o jogador e ataca automaticamente conforme comportamento e equilíbrio; não usar pet para virar simulador idle.

- Identidade amigável/domada, aparência fofa, rosto legível, variante de raridade visualmente compreensível. Coleção com silhueta de espécies não descobertas.
- Mascotes ganham utilidade por raridade, sem dano exagerado e sem derrotar chefe passivamente. Testar dano, cadência, papel à distância ou perto, contribuição em coop e opções de evolução.
- A regra discutida de drop foi Heroica e Lendária; Incomum de chance baixa, Raro muito difícil, Épico/Lendário somente por forja. **CONFLITO:** telas posteriores mostram Comum 1% na Normal e outros números progressivos. Não modificar as chances nem escolher uma regra no escuro: recuperar tabela canônica vigente e perguntar se o proprietário mantém drop comum da Normal ou restringe tudo às duas dificuldades superiores. A auditoria de telas foi de apresentação, não autorização para alterar chances.
- Fragmentos: telas indicam 15 fragmentos geram um Comum da espécie, obtidos em Heroica/Lendária. Confirmar fonte, saldo e regra final. Mostrar “7 de 15”, custo de 15 e quantidade restante depois de criar, sem esconder saldo aos que têm o suficiente.
- Fusão exibida: dois mascotes da mesma espécie/raridade + materiais produzem um da raridade seguinte; fusão garantida, não falha. Validar quantidade definitiva por raridade e custos. Épico/Lendário somente forja conforme regra discutida.
- Mascote equipado ou protegido não pode ser consumido por fusão. Mostrar estado de proteção, cópias disponíveis, ingrediente e resultado; confirmar antes de gastar. Mostrar nascimento/evolução em destaque, com ação clara após o resultado.
- **Correção requisitada:** na forja, espécie que jogador ainda não possui deve continuar oculta, com silhueta/estado bloqueado; não vazar modelo, nome detalhado, raridades ou evolução. Se os fragmentos permitem criação sem possuir espécie, definir com o proprietário em que momento fica revelada (não antecipar).
- Tela separa “Este mascote” (Levar junto/Deixar no acampamento, proteger) de “Juntar e criar” (fundir, criar por fragmentos). Ação selecionada deve corresponder ao mascote certo, não ao mascote que aparece acompanhando na prévia.
- Loja de pets vende apenas aparência futura autorizada, não mascote mais forte, chance de drop ou fusão paga.

### 10.1. Apresentação na interface

A correção já mostrada na segunda rodada de telas (PC/cel) melhora hierarquia. Manter texto da regra de fragmentos no celular, saldo/custo na criação, ícones tocáveis de pelo menos 44 px, estados visíveis de possuir, raridade, equipado e protegido, distinção entre mascote selecionado e acompanhante. Evitar que uma fileira de dez ícones reduza o toque. Usar espaço livre para legibilidade, não encher com badges decorativos.

## 11. Pontuação e recompensas

- Nota da missão de F a SS conforme desempenho. Exibir maior nota e recorde por fase/dificuldade, solo/coop quando necessário. Mostrar tempo, maior combo, dano e golpes recebidos como estatísticas, não exigir todas como única fórmula.
- **Problema relatado:** personagem avançado mata monstros cedo demais e não alcança o combo exigido; nota SS fica impossível apesar de bom jogo. Corrigir fórmula para medir execução proporcional às oportunidades da fase; avaliar eficiência, dano evitado, objetivos e controle, não número bruto de golpes impossível de obter.
- Propostas: normalizar métricas pelo conteúdo/limite alcançável, considerar combos relativos ao número de alvos e acertos possíveis, criar desafio opcional nivelado se autorizado. Testar jogador forte que retorna à fase antiga e jogador iniciante em dificuldade adequada. Não reduzir dano global nem bloquear melhora de recorde artificialmente.
- Não conceder nota alta por ociosidade, mascote sozinho ou contagem manipulada. O servidor determina resultados e persistência; comparação justa solo/grupo.
- Tela de resultado: progressão e XP, recompensas e elementos de inventário, missões a coletar, ação “Próxima fase” destacada quando disponível, voltar e repetir/escolher dificuldade. Não pressionar repetir dificuldade mais alta com prêmio exagerado por cima da campanha. Se progresso ainda não foi salvo, informar estado e resolver recuperação.

## 12. Multiplayer e praça

**RELATADO/PROPOSTA:** modo solo e grupos iniciais de até três jogadores (telas 1/3 e três participantes); meta de até cinco após testes de rede, escala, tamanho de fase e controle. Não confirmar cinco como capacidade atual.

- Acampamento/Praça da Ressonância: ambiente social 2D lateral, possibilidade de descanso, troca de herói, inventário, loja, missões, habilidades e grupo.
- Instâncias de lobby: discussão entre 20/30/50/70 e proposta de 50. Limite real depende de telemetria mobile/rede. Culling por distância e spawns espalhados, sem ocultar jogadores relevantes; possibilidade de entrar com amigos e priorizar agrupamento, não exceder capacidade de servidor de forma insegura.
- Group flow: aberto para todos ou só com código, lista de equipes, líder, nomes e níveis, começar/sair. A interface indica status, vagas, requisitos e se os amigos estão aptos. Evitar que novos jogadores fiquem presos em fila vazia.
- Cooperação efetiva: Lia marca/alveja e Mira controla área; ataques combinados, ajuda/recuperação de aliados, papel de cada herói; evitar dano passivo de pet.
- Escala por número de jogadores pode aumentar quantidade de monstros e ajustar chefes, sem sobrecarregar tela ou sacrificar legibilidade. Diferenciar quantidade, distribuição e desafio; medir solo, 2, 3 e 5 quando suportado.
- Em níveis diferentes, definir avança/recompensa validada por objetivos e elegibilidade individual; não usar grupo para pular progressão indevida nem impedir amizade legítima por padrão. Reconexão, saída de líder e desconexão precisa de regra coerente.
- Não depender de chat livre para ações essenciais; compatibilidade com controles de idade/plataforma.
- **FUTURO:** evento de raid com muitos jogadores e chefe controlado pelo próprio proprietário; não implementar antes de Re:Aria provar o sucesso. Avaliar servidores, comportamento justo, escalabilidade e segurança antes de aprovar.

## 13. Loja e monetização

**DECIDIDO:** monetização de aparência. Nenhum item aleatório pago, loot box paga, XP boost, equipamento de vantagem, revives vendidos ou dificuldade paga. O jogo inteiro deve poder ser vencido por habilidade e evolução gratuita.

- Categorias de pranchas: Destaques, Coleções, Personagens (aparências), Armas (aparências), Pets (aparências), Efeitos, Emotes, Pacotes e Passe. “Passe”/categorias futuras não viram monetização automática; só abrir quando houver proposta aprovada e sem vantagem.
- Coleção inicial relatada: Ídolos Astrais; Estrela do Eco (traje da Lia), Lira da Ribalta (visual de arma), Som da Ribalta e Aurora (efeitos), Noite de Estreia (pacote com quatro itens). Confirmar nomes/disponibilidade em catálogo real.
- Preços de demo visualizados: 399/99/79 Robux e pacote 549 Robux (economia exibida 107 sobre 656). São propostas históricas ilustrativas, **não autorizam cobrança nem preços reais**. Validar cálculo de pacote e itens já possuídos. Não inventar promoções ou contagem regressiva.
- Produto: imagem fiel do item, personagem a que pertence, peças, prévia visível, “Só aparência: não muda a força”, preço transparente e confirmação. Não cobrar durante demo. Distinguir experimentar, comprar, em uso e guardado.
- Provador com giro 360° quando na tela de visualização própria, exemplos de ataques permitidos e vitória; câmera do combate continua lateral. Efeitos pagos não podem esconder avisos de ataque nem confundir identidade.
- Pacotes exibem exatamente o conteúdo. Não criar bônus de força, loteria, pressão de escassez ou acesso antecipado a uma vantagem.
- Qualquer ativação de compra real, preço ou serviço pago depende do proprietário, revisão de requisitos Roblox e teste de entrega idempotente.
- Consultar [pesquisa de mercado](PESQUISA-MERCADO-2026-12-27.md) sobre monetização, retenção e lançamento; não estimar receita sem coortes reais.

## 14. Interface e UX — padrões

### 14.1. Fluxo e telas existentes

Entrada → seleção de personagem → acampamento → mapa/ficha → grupo (opcional) → início da luta → resultado → próxima fase/repetição/acampamento. Menu de personagem acessa Equipamento, Visual, Mascotes, Forja, Coleção, Títulos; árvore de talentos e Crônicas acessíveis por botões próprios. Configuração inclui música, efeitos, distância da câmera, tremor e teclas.

- Visual da interface usa painéis marinho escuros, hierarquia azul para ação primária, ciano para títulos, verde para ganho, dourado para moeda/raridade quando pertinente; sinais com texto além de cor. Manter silhueta e layout próprio, não copiar interface proprietária.
- Logo final Re:Aria, letra definitiva a confirmar; “AVENTURA” é apenas rótulo provisório. Títulos/números mostrados em simulador podem ser fictícios.
- Alvo mínimo de toque de 44 px no celular; medir região clicável real, não inferir por foto. Respeitar safe area, barra nativa, textos legíveis, contraste, navegação e retorno coerente. Evitar abas demais no mesmo espaço, texto cortado e botões sem explicação.
- Ações perigosas/consumo pedem confirmação clara; fechamento de tela não deve perder alterações silenciosamente; confirmação acessível, desfazer quando permitido.
- A configuração de tecla informa conflitos, redefine padrão com confirmação e mantém controle por toque. Preservar ajustes do usuário quando o salvamento suportar.
- Ícones, nomes de raridade, subtítulos de ação, marca “E”, cadeado e estados de seleção consistentes. Não repetir informação só para ocupar espaço.

### 14.2. Mapa — alterações de auditoria

Revisões de mapa PC e celular (844×390 no simulador) mostram a divisão aceita da primeira vista e detalhes:

- Primeira vista: número/nome da fase, dificuldade, de perto/de longe/chefe, arte de cenário e monstros, recorde, “Missões e prêmios” com estado e chance relevante, ações Equipamento, Em grupo, Iniciar.
- Detalhes: missões, recompensas, nível da peça, material, chance do mascote por raridade, voltar. Não mudar probabilidades; explicar a chance por vitória e a dificuldade selecionada.
- Caminho de dez fases com cadeado, número e nota; bloqueio informa o requisito. Fase 10 bloqueada não antecipa chefe/narrativa.
- Estado de missão pronta não é resultado da revisão visual; cenas de teste eram diferentes. Evitar tratar diferença de estado como comparação de UX.
- Textos claros: “1 missão concluída”/“1 missão pronta para receber” de acordo com a regra, não “1 pronta” ambíguo. Evitar “?” sem função clara, botões muito juntos, pequenos números e percentuais.
- Informações de história no mapa são opcionais e breves, sem duplicar Crônicas. Testar que o jogador encontra próxima fase e missões com um toque, sem esconder o caminho.

### 14.3. Auditoria das telas relatadas

A primeira revisão visual usava 11 pranchas com códigos (PC 1A–7F, Fase_1–10, Chefe_1–10, celular C1–C18). Não há conclusão de teste de toque por fotos. Para cada rodada registrar código, problema, impacto, solução mínima e evidência de antes/depois.

| Grupos | Foco |
|---|---|
| 1A–1E / C1–C3 | Entrada, personagem, acampamento, configurações; botão Jogar claro; acesso a Crônicas. |
| 2A–2F / C4–C6 | Mapa, grupo, estados e resultado; leitura de dificuldade, requisitos, recompensas. |
| 3A–3F / C9–C12 | Equipamento, atributos, forja, visual e arma; item instância, comparação, prévia e legibilidade. |
| 4A–4F | Árvore, composições, detalhe e confirmação; adaptação real ao celular sem densidade excessiva. |
| 5A–5F / C15–C16 | Loja, coleção, pacote, provador, pet futuro; transparência e não venda de força. |
| 6A–6F / C13–C14 | Mascotes, fusão, proteção, fragmentos e resultado; nenhuma revelação prematura. |
| 7A–7F / C7–C8 / C17–C18 | HUD, grupo, vitórias, listas cheias; leitura, progressão e recordes. |
| Fase_1–10 / Chefe_1–10 | Contraste, silhueta, variedade, escala; ignorar corpo antigo do chefe 10 nas avaliações que precedem a troca. |

As pranchas são simulator, não capturas finais de Roblox real. 7E/7F tinham 30 itens fictícios para stress de lista; não transformar em catálogo. Repetir testes em telas estreitas, 844×390, proporções diversas, PC, gamepad e safe areas nativas.

## 15. Backend, segurança e administração

### 15.1. Princípio

**Servidor autoritativo.** Cliente comunica intenção e desenha o jogo; não tem autoridade para saldo, XP, drops, dano, cooldown, mana, talento, vitória, notas de classificação, fusão, desbloqueio ou compra. Usar Luau estrito, código modular, Rojo, testes automatizados e salvamento durável conforme arquitetura escolhida. Não mudar tecnologia sem justificar.

### 15.2. Escopo antitrapaça de alta prioridade

| Sistema | Verificação exigida |
|---|---|
| Combate | Cadência, ordem de ação, estados válidos, recursos e dano determinados pelo servidor. |
| Movimento | Mudanças plausíveis conforme regras, com tolerância à rede e habilidades legítimas; evitar falsos positivos. |
| Equipamento | Propriedade de instância, tipo, nível, raridade, atributos, compatibilidade e ação autorizada. |
| Pet | Propriedade, proteção, fusão, fragmentos, custo e efeito real; sem consumo/duplicação inválida. |
| Loja | Produto existente, propriedade ou confirmação de compra elegível; disponibilidade e entrega idempotentes. |
| Missões/XP | Objetivo e elegibilidade conferidos; recompensa concedida uma vez por condição autorizada. |
| Fases/notes | Vitória autenticada, dificuldades desbloqueadas, dificuldade e recorde calculados de forma confiável. |
| Save/coop | Operações consistentes, concorrência, reconexão, recuperação e privilégios por sessão. |
| Admin | Permissão por função, validação de entrada, trilha de alterações, revisão e rollback autorizado. |

Não publicar vulnerabilidades reproduzíveis, credenciais, detalhes sensíveis de testes de bypass ou dados de jogadores. Evidência de suspeita não é prova de fraude; usar detecção conservadora, comportamento legítimo em rede ruim, acessibilidade, revisão e possibilidade de contestação. Não banir com uma única indicação não confirmada.

### 15.3. Sentinela — proposta histórica, não autoridade

O proprietário estudou um sistema de sentinela, com outro participante observando ações suspeitas no coop. A conversa incluiu preferência por PC, mobile quando não houver PC suficiente, rotação se alguém desempenhar o papel repetidamente (quinta sequência → trocar na sexta) e proposta para partidas solo. **PENDENTE:** desenho final e viabilidade.

- Um dispositivo ou jogador nunca é fonte final de verdade. Um relato de sentinela é um sinal auxiliar, não veredito automático.
- Preservar privacidade, não expor dados pessoais ou exigir denúncias de voz/imagem, não coletar tráfego do dispositivo. O papel não concede privilégios que permitam prejudicar outro jogador.
- Não obrigar jogador solo a formar grupo sem aprovação. Sentinela não substitui validação do servidor. Desabilitar se prejudicar experiência, custo de matchmaking ou segurança.
- Testar falsos positivos, abuso de denúncia, conluio, desconexão e equidade entre plataformas. Qualquer sanção exige processo seguro.

### 15.4. Controle administrativo com Supabase

**IDEIA solicitada:** painel para ajustar dificuldade e XP no servidor sem precisar alterar manualmente cada arquivo da experiência. Existe menção a painel administrativo no histórico do repositório, mas não foi auditado nesta consolidação. Confirmar se Supabase já foi conectado e qual versão está ativa.

Proposta de contrato funcional:

- Configuração versionada por mundo/fase/dificuldade, com multipliers/valores de XP, missões, recompensa, parâmetros de chefes e nível recomendado dentro dos limites acordados.
- Painel somente para administradores autorizados. Segredos no servidor/ambiente apropriado, nunca no cliente Roblox, HTML público ou repositório. Regras de acesso mínimo e registros de mudanças.
- Validar tipos, intervalos, dependências e versão. Preview de impacto e teste em ambiente separado; alteração explicita versão/data e não deve mudar retroativamente partida ativa de forma injusta.
- Publicar configuração por ação autorizada; conservar última versão válida, rollback e fallback seguro se serviço estiver indisponível. Sem confiar em valores do cliente.
- Separar economia e saves persistentes de parâmetros experimentais. Não duplicar autoridade de saldo entre DataStore/Supabase sem arquitetura aprovada. Nenhuma migração automática.
- Registrar mudanças em logs minimizados e observar XP/min, taxa de vitória, duração e abandono para decidir manter/reverter.
- Não tornar público controle operacional nem anotar chaves ou detalhes de segurança. Não alterar conta Supabase, dados reais ou custos sem autorização.

## 16. Mobile, desempenho e QA

Celular é prioridade absoluta de usabilidade; simulador ajuda comparar telas, não valida FPS no Roblox real. Meta histórica de avaliação: mínimo 9/10, excelência 9,5, por área e com evidência. Não confundir nota de IA com diversão observada.

### 16.1. Checklist de lançamento

- [ ] Câmera e controles reproduzem a movimentação aprovada, sem travamento.
- [ ] Combos e evoluções funcionam com PC/toque/controle e são legíveis no HUD.
- [ ] Silhuetas, alerta, projéteis, notas e inimigos permanecem visíveis nas cenas maiores.
- [ ] Toda interface suporta toque 44 px, safe area e texto legível em aparelho real.
- [ ] Todas as dez fases, subchefes 5/10, chefes e dificuldades são atravessáveis conforme progresso aprovado.
- [ ] XP/missões não favorecem rota trivial e não têm teto diário de nível.
- [ ] Equipamentos, forja, proteção de pet, fragmentos e recompensas são consistentes.
- [ ] Nota SS é possível em fase anterior com personagem avançado, sem ação artificial.
- [ ] Revive de solo/grupo e derrota são coerentes e não duplicam recursos.
- [ ] Grupo, saída, desconexão e reconexão não perdem progresso ou desbalanceiam recompensas.
- [ ] Loja é claramente cosmética e sem cobrança não autorizada.
- [ ] Crônicas opcionais desbloqueiam corretamente e não antecipam surpresas.
- [ ] Performance validada em dispositivos reais, com memória e frame time, no pior cenário de combate cooperativo.
- [ ] Requisitos de Roblox Select/classificação, conta, disponibilidade e segurança verificados antes de divulgar para o público de 10 anos.
- [ ] Funil e métricas de retenção testados em build autorizada, não apenas robôs.
- [ ] Sem falhas P0 abertas; regressões registradas; proprietário aprovou as mudanças que exigem decisão.

Metas propostas para teste: 30 FPS sustentáveis no aparelho-base, 60 quando suportado; observar p95 de tempo de quadro, memória, picos, recuperação após reentrada. Não prometer hardware que não foi testado. Reduzir peças/efeitos decorativos e trabalhos fora da câmera antes de remover informações de combate.

### 16.2. Regressão dos relatos priorizados

| Tema | Teste de aceitação |
|---|---|
| XP acelerado/teto | Acompanhar curva por fase e sessão; progresso legítimo além de 15 níveis no dia sem bloqueio artificial. |
| Pet oculto | Espécie não descoberta permanece oculta em coleção/forja; revelar só na condição aprovada. |
| Forja e instâncias | Item específico elegível continua selecionável mesmo com cópias de raridade superior. |
| Chute | Sequência repetida respeita cadência, dano e tempo de recuperação válidos. |
| Chefe/dano de proximidade | Nenhuma estratégia de vitória passiva; toda zona perigosa tem contrajogo. |
| Nota SS | Personagem mais forte pode obter nota alta por desempenho real; respeitar solo/coop. |
| Ataque da Mira | Projétil em escala coerente e identificação de orbe, hitbox e efeito. |
| Equipamento nv1/10/20 | Regras de obtenção, uso e evolução sem itens impossíveis de obter no nível recomendado. |
| Dificuldade alta inicial | Progressão exige nível/estratégia/equipamento recomendados sem impedir execução excepcional. |
| Árvore | Cada escolha tem transformação coerente e interação; não trocar poder-base por instrumento sem aprovação. |
| Toque e menus | Safe area nativa, região de toque, layout lotado, scroll, filtros e voltar. |

Documentar reprodução em ambiente autorizado e não publicar métodos abusivos. Relatório de robô não é teste humano. Usar o mesmo build/seed antes e depois quando cabível e testes com usuários reais de diferentes níveis e plataformas. As imagens antigas servem para preservar estilo, não provar correção.

## 17. Lançamento, pesquisa e métricas

Leia [PESQUISA-MERCADO-2026-12-27.md](PESQUISA-MERCADO-2026-12-27.md) para dados de mercado, concorrentes, fontes e requisitos atualizados. Não confundir sucesso financeiro com número de visitas acumuladas.

- Primeiros cinco minutos: entrar no jogo rapidamente, fazer ataque e habilidade, compreender objetivos, recompensa e avançar. Testar sem tutorial falado pelo desenvolvedor.
- Medir primeira sessão, primeira vitória, início fase seguinte, D1/D7/D30, uso de talentos, vitória/abandono por fase e dificuldade, origem de usuários, coop, desempenho mobile e economia. Segmentar por versão/coorte e origem, não por dados pessoais desnecessários.
- Playtest com 20–30 usuários novos para observação qualitativa; depois 100–300 se viável e autorizado, medição por coorte. São metas de recrutamento propostas, não obrigação ou prova estatística.
- Requisitos atuais de acesso Select (9–15) e verificação Roblox precisam ser confirmados no painel. Fase inicial elegível de 16+ e avaliação da plataforma segundo regras vigentes; não contornar proteção etária. Não gastar com taxas ou ads sem autorização.
- Divulgação original: vídeos curtos de combos, chefes, personagens e evolução; imagens fieis, localização PT-BR inicialmente, inglês e espanhol quando revisados. Não usar propriedade de terceiros nem divulgar spoilers.
- Marketing após retenção, não comprar tráfego artificial. Monetização cosmética, sem predispor criança a pressão de compra.
- Metas de qualidade antes de escalar; não publicar sem autorização do proprietário.

## 18. Produção com agentes e governança

**Pedido recorrente:** 20 papéis focados, coordenados por chat principal. Quando um agente termina, revisar entrega e passar outra tarefa útil; não deixá-lo ocioso nem criar trabalho artificial. Não executar todos se limite, custo, conflitos ou capacidade de ferramentas não permitem. A regra anterior do estúdio indicava no máximo cinco simultâneos; o proprietário pediu depois ativação de 20 agentes focados e operação relatou 10/12 em determinadas rodadas. A quantidade real simultânea deve respeitar recursos e autorização do proprietário; **20 são responsabilidades, não garantia de 20 processos ativos**. Não spawnar agentes desnecessariamente.

Papéis oficiais históricos, preservados do [ESTUDIO.md](ESTUDIO.md) com especializações atuais:

| # | Papel | Responsabilidade |
|---:|---|---|
| 01 | Diretor | Chat principal, coordena, delega/reutiliza agentes, integra, comunica ao proprietário. |
| 02 | Personagens e monstros | Lia/Mira, proporção, silhueta, formas corrompidas, bestiário e pets. |
| 03 | Cenários | Identidade das dez fases, plataformas, fundo, arena. |
| 04 | Mecânicas | Ataques, árvore, combos, revive e interação. |
| 05 | HUD | Vida, mana, notas, interação e avisos. |
| 06 | Jogabilidade | Fluidez, controles, toque, gamepad e câmera. |
| 07 | Diversão/experiência | Pesquisa e testes humanos; nota baseada em evidência, não opinião fingida. |
| 08 | Animações | Tempos, poses, resposta e transição. |
| 09 | Efeitos | Golpes, projéteis, legibilidade, identidade cromática. |
| 10 | Iluminação | Profundidade e contraste sem perda de leitura. |
| 11 | Áudio | Trilhas originais, abertura, dez faixas instrumentais, feedback. |
| 12 | UI/UX | Mapa, loja, inventário, forja, árvore, Crônicas, acessibilidade. |
| 13 | IA | Padrões, resistências, subchefes e chefes, contrajogo. |
| 14 | Balanceamento | Curvas de dano, HP, XP, XP/min, dificuldade e composição. |
| 15 | Progressão/conteúdo | Missões, equipamentos, raridades, pets, desbloqueios, títulos. |
| 16 | Performance | Aparelhos reais, tempo de quadro, memória, rede e otimização. |
| 17 | Arquitetura | Autoridade de servidor, código, segurança, dados, administração. |
| 18 | QA | Regressões, simulações, testes reais, versões e reproduções privadas. |
| 19 | Pesquisa | Mercado, comparação, descoberta, localizar evidências e oportunidades. |
| 20 | Auditor independente | Verifica entrega, nota com evidência, aprova/reprova conforme mínimos. |

**Ciclo:** pesquisar → diagnosticar → propor → solicitar decisão quando necessária → implementar o autorizado → integrar → testar → comparar → auditar → corrigir → validar → documentar. Um responsável por arquivo, sem edições concorrentes conflitantes. Integrador confere versão/branch/commit, testa novamente após integração. Agente não implementa nova ideia como se fosse regra do proprietário. Enviar comparações visuais quando trabalho altera arte/telas/fluxo. Documento não exige fabricar imagens novas quando a entrega for exclusivamente documental.

**Prioridade de modelos:** tarefas de auditoria/arquitetura/bugs difíceis usam raciocínio adequado; implementação/testes moderados; tarefas simples/documentação usam recursos proporcionais. Não desperdiçar capacidade com agentes repetindo o mesmo trabalho.

### 18.1. Prioridade de backlog

| Prioridade | Tarefas |
|---|---|
| P0 | Autoridade de servidor, inconsistências de dados/drop/forja, segurança admin, regressões de salvamento, estado de publicação e idade. |
| P1 | Nova filosofia de árvore com catálogo aprovado, combos direcionais, melhorar dificuldade sem mexer na esquiva, chefes/subchefes, curva de XP por missão, armaduras 1/10/20, revive, nota SS, mobile e coop. |
| P2 | Crônicas, telas e textos, coleção/pet, identidade visual de equipamento, loja cosmética, áudio e trilhas, métricas, localização e criativos. |
| P3 | Acabamento e variabilidade opcional validada, desafios extras, eventos sustentáveis. |
| P4 | Mundo 2, classes/instrumentos novos, muitos personagens, PvP, guilda, comércio, raids grandes com chefe controlado pelo proprietário. |

As prioridades significam urgência e dependência, não autorização automática. Não refazer menus ou Lia por estética quando problema é balanceamento. O relatório de cada rodada informa o que foi feito, o que passou/falhou/não foi verificado, evidências e pontos que precisam de aprovação.

## 19. Registro explícito de decisões pendentes

Antes de completar detalhes, os agentes devem responder o que está verificado no código e perguntar somente o que depende do proprietário:

1. Catálogo final de nós da Lia e Mira, minihistórias e efeito de afinidade (empate inclusive), número de pontos limite e níveis.
2. Habilidade 3 atual da Lia: confirmação de nome, efeito base e interação com notas, dada a coexistência de versões antigas.
3. Valores reais da Mira: cadência, distâncias de ataque, área da Ruptura, efeito de Repulsão/Singularidade, marca Peso se usada.
4. Nome/lista canônica das dez fases, monstros, todos os chefes e os subchefes 5 e 10.
5. Descobertas da Lia nas fases 1–4/5–8, definição de mana, libertação da Mira e significado das vitórias por dificuldade; revisar arquivo de Crônicas.
6. Fórmula de nível/dificuldade e regras de desbloqueio de fase/dificuldade; curva XP, parâmetros e fonte de XP repetível; garantir acesso a equipamento nv20 antes da luta que o exige.
7. Tabelas finais de equipamento e drop, forja, materiais, acessórios, conversão de peças antigas e visual aprovado dos três conjuntos.
8. Resolver conflito de drop Comum Normal versus somente Heroica/Lendária; confirmar chances por espécie/raridade, fragmentos, fusões e visibilidade ao criar.
9. Definição operacional de um revive, pontuação SS calibrada e composição de grupos, cap de lobby, reentrada e economia coop.
10. Design e viabilidade Sentinela; backend admin e segurança; serviços e gastos apenas se autorizados.
11. Nome da deusa e textos/lore reveláveis, música original final, localização, logo e telas finais.
12. Estado real do Roblox Select, hardware-base mobile, dados de playtest, plano de lançamento, preços cosméticos caso aprovados.

Não é necessário perguntar tudo de uma vez. Resolver as dependências da próxima etapa em pequenos lotes e incluir decisão datada em documento canônico. Sem resposta, preservar sistema existente ou protótipo isolado, jamais fingir aprovação.

## 20. Histórico, rastreabilidade e revisão

- **23/12:** documentação antiga do jogo de uma personagem e poucos cenários; tema musical, corpo de Lia, ramo antigo de talentos, UI e método de estúdio.
- **24–26/12:** relatos e imagens de dez fases, mascotes, forja, loja cosmética, Mira, Crônicas, grupos e dispositivos; não equivalem a auditoria independente do código.
- **27/12:** pesquisa de mercado salva no GitHub; consolidação da filosofia nova de evolução, combate, progressão, correções e produção neste GDD.
- **Regra de manutenção:** decisões adicionais aprovadas entram com data, origem, área, status e impacto. Atualizar GDD sem remover ressalvas até resolver pendência. Discussão do proprietário prevalece; preparar proposta antes de substituir sistema que ele já aprovou.

### Limites desta versão

Consolidação das conversas e documentos acessíveis, não exportação literal de todas as conversas privadas ou inventário do código atual. O repositório público ainda contém documentos históricos e pode não refletir a build local mais recente. Não foi executado Roblox Studio nem testado o jogo durante esta entrega; não foram alterados código, arquivos de save, servidor, loja, Supabase ou publicação. Os números ilustrativos, tabelas conflitantes e histórias de exemplo mantêm status de proposta. Detalhes de segurança e revelações narrativas reservadas ficam fora deste arquivo público até tratamento apropriado.

**Próxima ação recomendada:** proprietário e diretor validam os pontos pendentes que afetam os sistemas em desenvolvimento. Auditor confirma baseline atual, sem refazer a Lia ou movimentação, e os responsáveis implementam apenas evoluções aprovadas, balanceamento e correções com testes.

**Objetivo final:** Re:Aria deve ser reconhecido como um jogo original no Roblox, com combate lateral delicioso de aprender, personagens que evoluem com a própria história, chefes que exigem habilidade e uma comunidade que volta por diversão — e não por obrigação.
