# Plano de Design — Site Psi Mariana Saraiva

Documento estratégico e de identidade visual para o site institucional da psicóloga **Mariana Saraiva Ferreira** (CRP 06/177226), abordagem **Terapia Cognitivo-Comportamental**, atendendo presencialmente em Mogi das Cruzes e online.

---

## 1. Objetivos do site

O site existe para resolver três problemas de uma vez. Primeiro, **gerar agendamentos**: hoje o canal principal de conversão é o WhatsApp, e toda decisão de design deve facilitar esse caminho. Segundo, **transmitir credibilidade clínica** — público jovem-adulto pesquisa antes de marcar a primeira sessão e precisa enxergar formação, abordagem e CRP sem esforço. Terceiro, **oferecer acolhimento desde o primeiro segundo**, porque procurar terapia já é em si um movimento delicado e o site é frequentemente o primeiro contato.

A meta numérica realista para a primeira versão é simples: cliques no botão de WhatsApp como métrica primária, tempo de leitura na seção "Sobre" como métrica secundária.

## 2. Persona-alvo

A persona é jovem-adulta entre 15 e 35 anos, igualmente distribuída entre gêneros, residente principalmente nas regiões Monte Líbano e Vila Oliveira (Mogi das Cruzes) ou em qualquer cidade no caso do online. Acessa o site majoritariamente pelo celular, frequentemente fora do horário comercial, muitas vezes vindo de uma busca no Google ou de um clique no perfil do Instagram. Está em estágios variados — desde "estou pensando em começar terapia" até "preciso de uma sessão essa semana". O design precisa funcionar bem para ambos os extremos: oferecer informação tranquilizadora para quem ainda explora, e um caminho curto até o WhatsApp para quem já decidiu.

## 3. Arquitetura de informação

A versão 1 será uma **single-page** (rolagem contínua) com âncoras no menu, decisão tomada pelos seguintes motivos: o volume de conteúdo cabe confortavelmente em uma página, single-pages convertem melhor em sites de profissionais autônomos, e o SEO local não exige estrutura multi-página neste estágio. A ordem das seções segue o funil de decisão do visitante:

1. **Hero** — nome, posicionamento curto, foto, dois CTAs (WhatsApp primário, "Conhecer a abordagem" secundário scrollando para "Sobre").
2. **Sobre** — apresentação em primeira pessoa, formação resumida, CRP destacado, foto opcional adicional.
3. **Como trabalho** — explicação acessível da Terapia Cognitivo-Comportamental, em linguagem leiga, sem infantilizar.
4. **Para quem** — públicos atendidos (adolescentes, adultos jovens), questões mais comuns (ansiedade, autoconhecimento, transições de vida), modalidades (presencial / online).
5. **Depoimentos** — três a quatro cards curtos e anônimos (ou com primeiro nome + idade), conforme conformidade ética do CFP.
6. **Blog / Artigos** — preview de três posts mais recentes em cards horizontais, com link para "ver todos" (pode levar a uma futura página interna).
7. **FAQ** — quatro a seis perguntas em accordion: "Como funciona a primeira sessão?", "Qual o valor?", "Atende convênio?", "Online funciona mesmo?", "Quanto tempo dura a terapia?", "Adolescente precisa de autorização dos pais?".
8. **Contato** — formulário curto + canais diretos (WhatsApp, Instagram, e-mail se houver) + mapa estilizado da região atendida.
9. **Rodapé** — nome completo, CRP, copyright, links sociais, mini-disclaimer ("Este site não substitui atendimento de urgência. Em emergências, ligue 188 — CVV.").

## 4. Identidade visual

### 4.1 Paleta de cores

A paleta segue o briefing — salmão como cor protagonista, complementares discretas, nada saturado demais. O salmão não é um único tom: trabalhamos com uma família que vai do quase-bege ao salmão médio, garantindo hierarquia sem precisar recorrer a cores quentes agressivas.

| Token | Hex | Uso |
|---|---|---|
| `--bg` | `#FBF6F2` | Fundo principal, clima quente neutro |
| `--bg-soft` | `#F5E9E2` | Fundo de seções alternadas, cards |
| `--salmon` | `#E8A598` | Cor de marca, acentos, ícones |
| `--salmon-deep` | `#D88574` | CTAs, hover states, links ativos |
| `--salmon-soft` | `#F2C8BD` | Backgrounds de chips, badges |
| `--sage` | `#A8B5A0` | Complementar fria sutil (tags, ícones de apoio) |
| `--ink` | `#3D2E2A` | Texto principal — marrom muito escuro, mais quente que preto puro |
| `--muted` | `#8C7873` | Texto secundário, metadados |
| `--line` | `#EAD9CF` | Bordas, divisores |
| `--white` | `#FFFFFF` | Cards elevados |

A escolha de **não usar preto puro** no texto reduz o contraste agressivo e mantém a sensação acolhedora. O sage entra raríssimo, em ícones e tags, justamente para dar a "respirada" complementar sem competir com o salmão.

### 4.2 Tipografia

Combinação de **uma serif elegante para títulos + sans clara para corpo**:

- **Títulos:** *Fraunces* (Google Fonts) — serif contemporânea, levemente expressiva, transmite cuidado e profissionalismo simultaneamente.
- **Corpo:** *Inter* (Google Fonts) — sans neutra, ótima legibilidade em telas pequenas.

Escala (base 16px):

| Uso | Peso | Tamanho desktop | Tamanho mobile |
|---|---|---|---|
| H1 hero | Fraunces 400 | 56px | 36px |
| H2 seção | Fraunces 400 | 40px | 28px |
| H3 card | Fraunces 500 | 24px | 20px |
| Corpo | Inter 400 | 17px | 16px |
| Pequeno | Inter 400 | 14px | 13px |
| Botão | Inter 600 | 16px | 16px |

Leading generoso (1.6 no corpo, 1.2 nos títulos) para reforçar respiro.

### 4.3 Tom de voz

Primeira pessoa ("Olá, sou a Mariana"), frases curtas a médias, sem jargão técnico-acadêmico desnecessário. Quando a TCC é citada, deve vir com tradução prática ("uma abordagem prática que ajuda a entender como pensamentos, emoções e comportamentos se relacionam"). Evitar absolutamente promessas de resultado ("vou te curar", "garanto que…") — código de ética do CFP veda esse tipo de comunicação.

### 4.4 Imagens e ícones

Foto principal da Mariana em luz natural quente, fundo desfocado, expressão acolhedora — não corporativa engessada. Ícones em estilo *outline* fino (1.5px), sem preenchimento, na cor `--ink` ou `--salmon-deep`. Texturas sutis (grão muito leve em alguns blocos) opcionais. Nenhuma foto de banco genérica de "mulher feliz olhando o pôr-do-sol" — descredencia.

## 5. Comportamento da navegação

O menu é o ponto onde "moderno" pode escorregar para "complicado", então as decisões aqui são deliberadas:

**Desktop:**
- Header fixo no topo, **transparente sobre o hero**, ganhando fundo `--bg` com sombra sutil ao iniciar o scroll (efeito "frosted glass" usando `backdrop-filter: blur(12px)` + cor com alpha).
- Logo à esquerda, links centralizados, botão "Agendar pelo WhatsApp" à direita em cor `--salmon-deep` sólida.
- Hover: cada link recebe um *underline animado* que cresce da esquerda para a direita em 200ms, na cor `--salmon-deep`. O link da seção atualmente visível mantém esse underline aceso permanentemente (rastreado por `IntersectionObserver`).

**Mobile:**
- Logo à esquerda, ícone hambúrguer animado à direita (três traços que se transformam em "X" com transição suave de 300ms).
- Ao tocar, abre **menu fullscreen overlay** com fundo `--bg-soft`, links em Fraunces grande (32px) centralizados, com **stagger animation** — cada link aparece com 60ms de defasagem, deslizando 20px de baixo para cima e fade-in. Botão WhatsApp grande no rodapé do overlay.
- Trava o scroll do body enquanto aberto.

**Botão flutuante WhatsApp:**
- Sempre visível no canto inferior direito, círculo `--salmon-deep` com ícone branco do WhatsApp, sombra suave (`0 8px 24px rgba(216,133,116,0.35)`).
- Aparece com fade-in após 1s da carga inicial, para não competir com o hero.
- Em mobile, posicionado 20px de cada borda; em desktop, 28px.
- *Pulse* sutil a cada 4s (escala 1 → 1.05 → 1) para chamar atenção sem irritar.

**Botão Instagram:**
- Não merece um botão flutuante próprio (poluiria); aparece em três lugares: header (ícone discreto ao lado do CTA WhatsApp), seção "Contato" (card grande lado a lado com WhatsApp), e rodapé.

## 6. Padrões de interação e microcopy

- **Formulário de contato**: três campos apenas (nome, WhatsApp, "como posso te ajudar?"). Validação inline, mensagens em tom acolhedor ("Falta só o seu nome 🙂" em vez de "Campo obrigatório"). Após envio, redireciona para o WhatsApp já com a mensagem pré-formatada — converter o lead onde ele realmente responde.
- **CTAs primários** sempre em `--salmon-deep`, texto branco, raio de borda 999px (pílula), padding generoso (14px 28px), sombra sutil. Hover: levanta 2px (`translateY(-2px)`) + sombra cresce.
- **CTAs secundários** em outline `--ink`, fundo transparente, mesmo formato.
- **Cards** com `border-radius: 24px`, sombra `0 4px 16px rgba(61,46,42,0.06)`, hover levanta 4px.
- **FAQ** em accordion nativo (`<details>/<summary>`) estilizado — sem JS, melhor acessibilidade, ícone "+" rotaciona 45° para virar "×".
- **Seção depoimentos**: carrossel suave em mobile (scroll-snap horizontal), grid em desktop. Sem setas ou dots — afordância pelo próprio scroll.

## 7. Responsividade

Mobile-first. Breakpoints práticos:

| Breakpoint | Largura | Comportamento |
|---|---|---|
| Mobile | até 640px | Coluna única, hero stacked (texto acima da foto), menu overlay |
| Tablet | 641–1024px | Hero 2 colunas, cards em grid 2 colunas |
| Desktop | 1025px+ | Hero 2 colunas com mais respiro, grid de 3 colunas em "Para quem" e blog |

Container central com `max-width: 1140px` e padding lateral fluido (`clamp(20px, 5vw, 48px)`).

## 8. Acessibilidade

Não-negociáveis:

- Contraste mínimo AA (`--salmon-deep` sobre branco passa; texto `--muted` só em fundos claros).
- Foco visível em todos os elementos interativos (`outline: 2px solid var(--salmon-deep); outline-offset: 3px`).
- Imagens com `alt` descritivo (foto da Mariana → "Mariana Saraiva, psicóloga, sorrindo, sentada em uma poltrona clara").
- Estrutura semântica: um `<h1>`, navegação em `<nav>`, seções em `<section>` com `aria-labelledby`.
- Botão flutuante WhatsApp com `aria-label="Abrir conversa no WhatsApp"`.
- Suporte a `prefers-reduced-motion`: todas as animações com duração > 200ms ficam reduzidas a 0 ou *fade* simples.

## 9. SEO local e técnico

- Title: "Psi Mariana Saraiva — Psicóloga TCC em Mogi das Cruzes e Online | CRP 06/177226"
- Meta description com palavras-chave naturais: "Psicoterapia individual para adolescentes e adultos. Atendimento presencial em Mogi das Cruzes (Monte Líbano e Vila Oliveira) e online em todo o Brasil."
- Schema.org `Person` + `MedicalBusiness` para aparecer melhor em buscas locais.
- Open Graph e Twitter Card com a foto principal.
- Sitemap.xml e robots.xml básicos.
- Cadastro no **Google Meu Negócio** (recomendação: configurar fora do site mas linkar dele).

## 10. Conformidade ética (CFP)

O Conselho Federal de Psicologia tem regras específicas (Resolução CFP nº 6/2019) sobre publicidade. O site precisa observar:

- **Permitido**: nome, CRP, formação, abordagem, modalidades, valores se quiser exibir, depoimentos com consentimento expresso e sem identificação não autorizada.
- **Vetado**: garantia de resultado, comparações com outros profissionais, autopromoção sensacionalista, antes-e-depois.
- O site não pode prometer cura nem usar linguagem que crie expectativa irreal. Evitar verbos como "transformo", "curo", "garanto".

## 11. Stack técnico recomendado

Para a versão entregue como protótipo: **HTML estático + CSS puro + JS mínimo**, sem framework. Justificativa: site institucional pequeno carrega rápido, fica trivial de hospedar (Netlify, Vercel, GitHub Pages — todos gratuitos para esse perfil), não cria dependência de manutenção. Quando vier blog real, migrar para um SSG (Astro ou Eleventy são as melhores opções para o caso).

Hospedagem sugerida: **Netlify** (gratuito + formulário de contato nativo + deploy via drag-and-drop ou Git).

## 12. Roadmap pós-V1

- Sistema de blog com CMS leve (Decap CMS ou Sanity).
- Página dedicada de cada artigo com schema de `Article`.
- Integração com Calendly ou similar para agendamento direto (opcional — depende se Mariana prefere triar manualmente pelo WhatsApp).
- Versão em inglês (opcional, depende de público internacional).
- Newsletter (Buttondown, ConvertKit) caso queira nutrir leads que não estão prontos para agendar.

---

## Próximos passos imediatos

O arquivo `index.html` entregue ao lado deste plano é o protótipo navegável. Para colocar no ar:

1. Trocar a imagem placeholder do hero pela foto profissional da Mariana.
2. Ajustar os textos de "Sobre" e "Como trabalho" caso ela queira nuances diferentes.
3. Substituir os depoimentos de exemplo por reais (com consentimento por escrito).
4. Subir em uma hospedagem (recomendo começar pela Netlify).
5. Configurar o domínio próprio (`psimarianasaraiva.com.br` por exemplo — verificar disponibilidade no Registro.br).
