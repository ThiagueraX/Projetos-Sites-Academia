============================================================
SISTEMA DE ANIMAÇÃO — ACADEMIA PREMIUM / HIGH-PERFORMANCE (CLEAN & FLUIDO)
============================================================

As animações no site da academia devem refletir a disciplina, a energia 
controlada e a alta performance de uma estrutura de alto padrão.

O objetivo é passar uma sensação de força, modernidade, sofisticação e 
movimento fluído, com animações precisas, firmes e cinematográficas.

NUNCA utilize animações exageradas, poluídas ou frenéticas.

Evite completamente:

- bounce infantil ou elástico exagerado
- elementos pulando ou descontrolados
- rotações desnecessárias (como halteres girando sem sentido)
- zoom agressivo em fotos de treino ou equipamentos
- efeitos de glitch
- parallax exagerado que atrapalhe a leitura dos planos
- textos e imagens voando de todas as direções
- animações rápidas demais ou piscantes
- elementos aparecendo de forma abrupta
- excesso de blur (foco excessivo em desfoque)
- animações simultâneas em múltiplos cards ao mesmo tempo

============================================================
PRINCÍPIOS DE MOVIMENTO
============================================================

Toda animação deve possuir:

- entrada suave e decidida
- aceleração natural (sensação de peso e controle)
- desaceleração progressiva
- duração adequada (entre 300ms e 600ms)
- easing refinado
- continuidade perfeita entre estados de interação

Utilize principalmente:

opacity
transform
scale
translate
clip-path

Evite animar propriedades pesadas (como width, height, margin ou padding) 
para prevenir re-layouts no navegador.

Prefira animações baseadas exclusivamente em transform e opacity GPU-accelerated.

============================================================
SCROLL REVEAL
============================================================

As seções (Modalidades/Aulas, Planos & Unidades, Estrutura, Personal Trainers, Depoimentos) 
devem surgir suavemente conforme o aluno rola a página.

Utilize:

opacity: 0 → 1

e pequenos deslocamentos verticais firmes:

translateY: 20px → 0

Exemplo de sequência visual:

bloco surge levemente abaixo
↓
entra com opacidade progressiva
↓
assenta perfeitamente na posição final

Não faça todos os elementos de uma tabela de planos ou grade de aulas entrarem juntos.
Crie pequenos delays encadeados (stagger de 0.08s a 0.1s) na ordem natural de leitura:

1. Título da Seção (ex: "Nossas Modalidades")
2. Subtítulo / Tagline descritiva
3. Cards de Aulas / Tabela de Planos / Equipamentos
4. Botão de Ação / Chamada para Matrícula (CTA)

============================================================
GALERIA, ESTRUTURA E FOTOS DE TREINO
============================================================

As fotos da estrutura, equipamentos de ponta, aulas coletivas e personal trainers 
devem transmitir padrão internacional e motivação.

Ao entrar no viewport:

opacity + scale sutil (ex: 0.98 → 1.0).

No hover (interação com card de aula, estrutura ou instrutor):

scale de no máximo 1.02 ou 1.03, com overlay de sombra suave.

Nunca utilize zoom agressivo. 

As fotos da academia devem parecer vivas, dinâmicas e imersivas sem prejudicar 
a navegação do aluno.

============================================================
BOTÕES DE MATRÍCULA E AULA EXPERIMENTAL (CTAs)
============================================================

Os botões de conversão (ex: "Agende uma Aula Experimental", "Matricule-se Agora", "Ver Planos") 
precisam de microinterações táteis e de resposta imediata.

No hover:

- mudança sutil na cor de fundo, gradiente ou iluminação suave na borda
- pequeno elevação vertical (translateY: -2px) ou scale(1.02)
- transição fluida e contínua

No active (ao clicar/tocar):

- compressão tátil sutil: scale(0.98)

O botão principal de matrícula nunca deve pular ou piscar freneticamente. 
Ele deve transmitir solidez, convite e prontidão para ação.

============================================================
NAVEGAÇÃO E LINKS DO MENU
============================================================

Os links do menu de navegação (Início, Modalidades, Estrutura, Planos, Localização, Contato) 
devem ter microinterações elegantes.

Utilize linha inferior animada que desliza na direção do cursor (underline slide) 
ou transição discreta de opacity e cor.

A animação deve ser responsiva e precisa, sem parecer lenta nem instantânea.

============================================================
HEADER
============================================================

O header fixo (sticky navigation) deve acompanhar a rolagem do aluno com suavidade.

Ao rolar a página:

- o fundo transparente transiciona suavemente para um tom escuro/sólido com alto contraste
- efeito de glassmorphism / backdrop-filter (blur) surge discretamente
- a altura do header diminui levemente (compactação do logo e padding)
- uma borda inferior sutil ou divisória minimalista pode aparecer

NÃO faça o header desaparecer abruptamente ou piscar.

============================================================
MENU MOBILE
============================================================

O menu mobile (hambúrguer) deve abrir como um painel lateral/gaveta de aplicativo fitness.

Utilize:

opacity
transform (translateX ou translateY)
clip-path

Os links de navegação e o botão fixo de "Aula Experimental" no mobile devem 
entrar em cascata rápida com pequenos delays (stagger).

O menu deve passar a sensação de um app nativo de alta tecnologia e performance.

============================================================
CARDS DE MODALIDADES, AULAS E PLANOS
============================================================

Para os cards que detalham as modalidades (Musculação, CrossFit, Pilates, Lutas, Spinning) 
ou os Planos (Black, VIP, Anual):

- no hover, elevação sutil no eixo Y (translateY: -5px)
- destaque discreto na borda com a cor de acento da marca
- contêiner interno da imagem com overflow: hidden para manter o efeito de zoom contido

Ao selecionar um plano em destaque (ex: "Mais Popular"), o card deve possuir um brilho 
ou aura estática/suave sem animações agressivas.

============================================================
TIPOGRAFIA E NÚMEROS DE IMPACTO
============================================================

Títulos marcantes, frases motivacionais e números estatísticos (ex: "+2.000m² de área", "100+ equipamentos") 
devem utilizar entradas graduais.

Exemplo para títulos:

opacity: 0 → 1
translateY: 15px → 0

Para contadores numéricos (se houver):
- contagem progressiva rápida ao entrar em tela, finalizando em no máximo 1.2 segundos.

Nunca faça letras soltas voarem ou girarem. A leitura dos preços e benefícios dos planos 
deve ser instantânea e clara.

============================================================
PAGE LOAD (CARREGAMENTO INICIAL)
============================================================

A apresentação da academia ao carregar o site deve passar energia e modernidade logo no primeiro frame.

Sequência coordenada para o Hero (Início):

1. Header desliza suavemente do topo
2. Imagem principal ou Vídeo em loop de treino ganha foco/clareza
3. Título principal (ex: "Sua melhor versão começa no primeiro treino") surge com impacto firme
4. Texto descritivo e diferenciais aparecem
5. Botão principal "Garantir Aula Experimental" se destaca
6. Indicador de rolagem (scroll indicator) ganha pulsação extremamente suave

NÃO utilize splash screens carregando por vários segundos. O futuro aluno deve 
conseguir agendar a visita ou ver os planos em instantes.

============================================================
EASING
============================================================

Priorize curvas de movimento que transmitam velocidade e controle.

Utilize curvas como:

ease-out
cubic-bezier(0.16, 1, 0.3, 1)  /* Entrada rápida com desaceleração elegante */
cubic-bezier(0.25, 1, 0.5, 1)  /* Movimento fluido para cards e modais */

Evite:

linear (para elementos de UI)
bounce exagerado
elastic sem controle

============================================================
PERFORMANCE E ACESSIBILIDADE
============================================================

O site deve rodar a 60fps em qualquer smartphone, inclusive durante o scroll rápido.

Priorize:

transform
opacity

Evite animar propriedades que gerem Layout Shift (CLS) ou travamentos em redes móveis.

Utilize `Intersection Observer` para disparar animações apenas quando o elemento 
estiver visível na viewport.

Respeite obrigatoriamente:

prefers-reduced-motion

Alunos/usuários com preferência por menos movimento devem ver a interface em estado 
estático ou com simples transições de opacidade.

============================================================
REGRA DE OURO
============================================================

A animação na academia é como a técnica do exercício: precisa de precisão, 
postura e controle, nunca de movimento desordenado.

O aluno deve sentir:

"Esta academia é moderna, estruturada, séria e fácil de me matricular."

e NÃO:

"O site está pesado e cheio de efeitos que atrapalham ver as aulas e preços."

Na dúvida entre animar um elemento ou deixá-lo estático:

MANTENHA ESTÁTICO.

============================================================
MOTION (BIBLIOTECA & COMPONENTES)
============================================================

Utilize a biblioteca Framer Motion / Motion configurada no projeto.

Crie componentes reutilizáveis para manter o padrão visual em todas as páginas:

- Reveal (para títulos, frases motivacionais e parágrafos)
- FadeIn (para ícones, logos e badges de diferenciais)
- Stagger (para lista de benefícios dos planos, horários de aulas e modalidades)
- ImageReveal (para galeria de fotos do espaço e equipamentos)
- AnimatedButton (para CTAs de matrícula e WhatsApp)
- SmoothHeader (para a barra de navegação superior)

Centralize as configurações de transição e curvas (easings) em um arquivo de tema 
(`motion.config.ts` ou similar) para manter consistência total.