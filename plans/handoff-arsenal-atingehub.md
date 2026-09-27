# HANDOFF — Arsenal Acelera → AtingeHub (mentoria de IA pra empresários)

> Cole este prompt numa conversa NOVA do Claude Code, aberta na pasta
> `C:\Users\mende\Projects\atingehub-stack`

---

## Objetivo

Absorver o modelo e o material dos repositórios da Acelera 360 (Kelvin) na **AtingeHub** —
a mentoria de IA do Gabriel pra empresários. O modelo do Kelvin é o blueprint do que o
Gabriel quer: mentoria + "arsenal" de ferramentas que o aluno usa com a própria marca.
Três frentes:

1. **Unificar o arsenal:** fundir as melhores skills do `accelera-skills` no plugin
   **AtingeHub Stack** (48 skills, v0.1.0, este repo), adotando o padrão `dna-empresa.json`.
2. **Fábrica de projetos de alunos:** avaliar o `a360-dev-multiagentes` como método pra
   criar SaaS/sites de alunos e clientes da AtingeHub do zero.
3. **Oferta "funcionário digital":** empacotar Hermes+Foreman como produto/módulo da
   mentoria (assistente IA no WhatsApp do empresário, custo ~R$225/mês, self-hosted).

## Contexto de quem pede

Gabriel Mendes, não-técnico, criador de conteúdo e mentor. Português claro, sem jargão.
A AtingeHub tem: identidade visual sóbria preto+papel+terracota SEM neon (memória
`reference_atingehub_identidade_visual`), site em produção `atingehub.com.br` (Astro + n8n),
posicionamento "vender o mapa, não IA" (memória `reference_conceito_mapa_posicionamento`),
AtingeHub OS v0.2 (Coordinator→Director→Employee em `ia-para-negocios\directives\os\`).
A ~60% de contexto, PARAR e gerar novo handoff.

## Licenças — o que pode e o que não pode (IMPORTANTE)

- **accelera-skills / a360-dev-multiagentes / hermes-setup / agent-foreman:** licença
  Acelera 360 — membros podem usar, copiar, **MODIFICAR e revender** produtos/serviços
  construídos com o material. Modificações pertencem ao membro. O que NÃO pode: repassar
  os repos originais pra fora do ecossistema Acelera.
- **galeed-community:** BSL 1.1 — pode modificar, usar em produção e prestar serviço a
  clientes; NÃO pode oferecer "Galeed hospedado" genérico concorrendo com a versão paga.
  Modificado pra um nicho/vertical com outro nome = OK (Kelvin confirmou na live de 02/07).
- Regra prática pra AtingeHub: **absorver padrões e skills adaptadas com marca própria, e
  nunca redistribuir os repos originais aos alunos** — aluno da AtingeHub que quiser o
  original entra no ecossistema Acelera (Gabriel é membro, não revendedor dos repos).

## Material disponível (já inventariado — não re-explorar do zero)

Clones locais em `C:\Users\mende\Projects\acelera-repos\`:

### 1. accelera-skills (~30 skills)
- Conceito central: **`dna-empresa.json`** — arquivo com identidade da empresa (marca, voz,
  visual, oferta, ICP) que TODAS as skills de geração leem. Skill `configurar-dna-empresa`
  gera via entrevista + scrape do site/redes + análise visual. Schema em `dna-empresa.schema.json`.
- Destaques por categoria: conteúdo (gerar-post-instagram, radar-pautas, gerar-explainer-animado,
  roteiro-retencao-youtube, gerar-video-remotion), ads (gerar-ads-publicidade, roteiro-copy-ads,
  gerar-video-higgsfield/heygen, pos-producao-ads), análise (mapear-concorrentes, baixar-criativos,
  diagnosticar-meta-ads, estrategista-trafego), vendas (arquitetar-funis, kickoff-cliente),
  material rico (gerar-paper-accelera — transforma aula/call em PDF editorial de 10-14 págs
  NA MARCA; gerar-caderno-exercicios — PDF preenchível), infra (preparar-vps-deploy,
  configurar-cicd-deploy), método (a360-experimento — ciclo ideia→teste→lição→skill).
- Dependências pagas em algumas: Higgsfield, HeyGen, Apify, ScrapeCreators, Firecrawl.

### 2. a360-dev-multiagentes (fábrica de software)
- 8 agentes (CTO, PO, Arquiteto, Arquiteto-back/front, 4 Devs paralelos, Integrador, Revisor)
  + 9 comandos (`/a360:iniciar` → `/a360:vamos` → `/a360:deploy`). Devs trabalham em
  worktrees git isoladas com "territórios" (zoning mecânico), smoke tests como portão,
  revisor de contexto limpo, checkpoint humano obrigatório, `LEARNINGS.md` (todo erro vira regra).
- 20 blocos de UI prontos (auth, settings, billing, members, analytics, permissions, CRM inbox,
  WhatsApp gateway...) sobre stack opinionada: Node 22, Next 15, Fastify, Supabase, Drizzle,
  Better Auth. 171 arquivos .md de metodologia.
- Uso na AtingeHub: (a) criar projetos de alunos/clientes do zero; (b) roubar padrões pros
  projetos existentes (revisor independente, HTC, LEARNINGS.md, travas mecânicas `/a360:travas`).

### 3. hermes-setup + agent-foreman (funcionário digital)
- Hermes = assistente pessoal IA open-source (Nous Research, MIT) no WhatsApp; recepção com
  Claude Haiku (barato). Foreman = fila que executa tarefas pesadas via Claude Code por
  ASSINATURA (custo fixo). Arquitetura: WhatsApp → Hermes (leve) → Foreman (pesado) → resposta.
- Custo por empresário: VPS ~R$25/mês + Claude Max ~R$200/mês. Setup em 3 skills guiadas
  (instalar-hermes, configurar-hermes, conectar-foreman). Allowlist de números.
- Encaixe óbvio: produto de entrada ou módulo premium da mentoria ("seu funcionário digital").

### 4. galeed-community (memória do negócio)
- Pra AtingeHub: caso de uso consultivo — implantar "memória do negócio" em clientes
  (a skill `galeed-caso-de-uso` do próprio repo monta pitch/proposta por setor). Piloto
  interno primeiro nos projetos do Gabriel (handoffs próprios no BPO e no Açaí).

## O que já existe na AtingeHub pra fundir (evitar duplicação)

- **AtingeHub Stack** (este repo): plugin local v0.1.0 com 48 skills; falta repo GitHub.
- **agencia-ia-pipeline** (skill global): metodologia "1 humano + N agentes", com `brief.json`
  por cliente — MESMA ideia do `dna-empresa.json`. Unificar os dois padrões (decidir formato
  único; provavelmente adotar o schema do dna-empresa por ser mais completo, mantendo o nome
  que o Gabriel preferir).
- **Módulo Studio do IA OS** (agência digital multi-tenant, 10 playbooks — memória
  `project_modulo_studio`) e **AtingeHub OS v0.2** (`ia-para-negocios\directives\os\`).
- Skills de negócio já instaladas: revenue-architecture, hacking-growth, receita-previsivel,
  oceano-azul, storybrand, ibeia-diagnostico.

## Plano sugerido (validar com Gabriel antes)

**Fase 1 — Curadoria e fusão do arsenal**
1. Listar as 48 skills do AtingeHub Stack vs as ~30 da Acelera; marcar: duplicada / melhor
   lá / melhor aqui / nova.
2. Adotar o padrão `dna-empresa.json` (rebatizado se o Gabriel quiser, ex: `dna.json` do
   método AtingeHub) e unificar com o `brief.json` da agencia-ia-pipeline.
3. Portar as skills vencedoras pro plugin com adaptações: PT-BR já está; trocar fallback
   de marca Acelera pelo fallback AtingeHub; remover dependências pagas sem alternativa.
4. Criar repo GitHub privado do AtingeHub Stack (pendência conhecida) e versionar.

**Fase 2 — Método pra projetos de alunos**
1. Testar o `a360-dev-multiagentes` num projeto-cobaia pequeno (ex: site/ferramenta interna).
2. Decidir o que entra no método AtingeHub: no mínimo LEARNINGS.md, revisor de contexto
   limpo e checkpoint humano.

**Fase 3 — Produto "funcionário digital"**
1. Montar 1 Hermes+Foreman de demonstração (pode ser o do próprio Gabriel — vira conteúdo).
2. Precificar: custo ~R$225/mês → definir preço de implantação + mensalidade.
3. Roteiro de implantação replicável (as 3 skills de setup já guiam; documentar o passo a
   passo AtingeHub por cima).

**Fase 4 — Conteúdo da mentoria**
1. Usar `gerar-paper-accelera` e `estruturar-curso-transcricoes` (adaptadas) pra transformar
   as aulas/lives da AtingeHub em material rico com a marca.

## Critérios de sucesso

- Plugin AtingeHub Stack v0.2 com arsenal fundido, padrão de DNA único e repo no GitHub.
- 1 projeto-cobaia rodado com o método da fábrica e lições registradas.
- 1 funcionário digital demo funcionando no WhatsApp com custo medido.

## Ressalvas

- Identidade AtingeHub: sóbrio, preto+papel+terracota, SEM neon — nada de estética "hype de IA".
- Posicionamento: vender "o mapa"/resultado, não a tecnologia.
- Nunca redistribuir os repos originais da Acelera; sempre versão modificada com marca própria.
- Dependências pagas (Higgsfield, HeyGen, Apify...) — o Gabriel já tem Higgsfield; o resto
  só com OK explícito.

## Referências

- Repos locais: `C:\Users\mende\Projects\acelera-repos\` (os 5)
- Memória Claude: `reference_acelera_repos_kelvin`, `project_atingehub_stack`, `reference_agencia_ia_pipeline`, `project_atingehub_os`, `reference_atingehub_identidade_visual`, `reference_conceito_mapa_posicionamento`, `project_modulo_studio`
- Análise completa feita em 03/07/2026 na conversa "repos Acelera → mapa de melhorias"
