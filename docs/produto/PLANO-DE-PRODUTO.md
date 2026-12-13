# Fuse Studio (repositório fusecanva): plano de produto
> Gerado em 13/12/2026 a partir da auditoria FUSE e de pesquisa de mercado. Commit: 15ed490. Para implementar com o Claude Code: comece pela seção 9.

## 1. Resumo em uma página

| Item | Resposta |
|---|---|
| O que é | Suíte de design visual no navegador (design, documentos, apresentações, quadro branco, planilhas, vídeo e sites), local-first e auto-hospedável, com formato aberto `.fuse` e IA com chave própria. Monorepo pnpm com 29 pacotes. |
| Para quem (hoje, no plano do repo) | Qualquer pessoa que use Canva; comunidade open source. |
| Para quem (recomendado) | Agências pequenas, equipes de marketing de PMEs, prefeituras, escolas e empresas brasileiras que precisam de peças com a marca, em quantidade, com dados sob controle (LGPD) e sem pagar por assento em dólar. |
| Por que alguém pagaria | Criação em lote a partir de planilha, kit de marca obrigatório, auto-hospedagem com dados no Brasil, IA sem créditos artificiais e exportação profissional para gráfica. São dores que o Canva atende mal ou só em planos caros. |
| Estado atual em uma frase | Pré-alpha (Onda 0 concluída localmente): muita funcionalidade já existe dentro de um `App.tsx` de 620 KB e de um servidor de 268 KB, os pacotes novos são quase todos esqueletos, o CI ainda deve falhar por um teste que lê dados fora do repositório, e o código público ainda cita o Canva na interface. |
| Nota da matriz FUSE | 59 de 100 (em construção, classe E). |
| Recomendação | **Reposicionar.** Não competir de frente com o Canva (265 milhões de usuários mensais). Cortar a v1 para "design + kit de marca + criação em lote + exportação para gráfica, auto-hospedável", e tirar já do repositório público tudo que cita o Canva, inclusive o nome do repositório. |
| 3 próximos passos | 1) Fase 0 de limpeza de propriedade intelectual: remover "Canva" da interface, dos scripts e dos índices visuais, e renomear o repositório (tarefas 1 a 3). 2) Charles decide o recorte da v1 e o nome (seção 2). 3) Desmontar o `App.tsx` só no caminho do editor de design e da criação em lote (Onda 1 reduzida). |

## 2. Nome, marca e domínio

### 2.1 Diagnóstico

- **O nome do repositório, `fusecanva`, usa a marca Canva.** É marca registrada de terceiro, no mesmo segmento. O repositório é público. Isso precisa mudar antes de qualquer divulgação (risco alto, inferido; não é parecer jurídico).
- **"Fuse Studio" não tem domínio livre:** `fusestudio.com.br`, `fusestudio.com`, `fusestudio.app` e `fusestudio.io` estão ocupados (Hostinger, 13/12/2026). O nome também é genérico (há vários estúdios chamados Fuse) e o README já avisa que a política de marca está pendente (ADR-020).
- `fusedesign.com.br` e `.com` também estão ocupados.

### 2.2 Nomes sugeridos (conferidos em 13/12/2026)

| Nome | .com.br | .com | Comentário |
|---|---|---|---|
| **Fuse Arte** | livre | livre | Recomendado se quiser manter a família Fuse. Curto, em português, ambos os domínios livres. |
| **Prancheta Aberta** | livre | livre | Comunica "aberto" e "ferramenta de criação"; bom para a versão open source e para o setor público. |
| **Estúdio Aberto** | livre | ocupado | Bom nome, só o .com.br livre. |
| Fuse Studio | ocupado | ocupado | Manter só como nome interno. |
| Arte Livre | ocupado | ocupado | Descartado. |
| Peça Pronta | ocupado | ocupado | Descartado. |

Busca no INPI pelo Charles antes de registrar (classes 9 e 42).

### 2.3 Riscos de marca e propriedade intelectual encontrados no código

| Achado | Evidência |
|---|---|
| A interface mostra "Canva IA" (25 ocorrências) e cita "Canva Marketing", "Canva Print", "Canva Code", "Canva Apps" | `apps/web/src/*.tsx` (exemplo: `TeamPeopleSettingsPage.tsx` linha 32) |
| Texto na interface: "Descubra exemplos de integrações observadas na auditoria do Canva" | `apps/web/src/AppsMarketplace.tsx` linha 281 |
| Componente e módulo com nome de recurso do Canva ("Dream Lab") | `apps/web/src/DreamLabPanel.tsx`, `apps/web/src/dream-lab.mjs` |
| Índice de 705 capturas de tela do Canva, com hash e tamanho | `VISUAL-REFERENCE-INDEX.csv` |
| Status de implementação medido por comparação de pixels contra capturas do Canva | `IMPLEMENTATION-STATUS.json` |
| Teste que compara fontes do produto com fontes observadas no Canva e lê a pasta `analysis/` (fora do Git) | `apps/web/tests/apps-font-crosswalk.test.mjs` |
| Scripts de registro e de folha de contato visual citam o Canva | `scripts/record-*.mjs`, `scripts/build-visual-contact-sheet.mjs`, 6 scripts em `apps/web/scripts/` |
| Cerca de 40 arquivos versionáveis com nomes de terceiros, já apontados pelo próprio repo | `docs/v2/GATE-0-RELATORIO.md`, pendência 4 |
| O diagnóstico do próprio repo diz que o corpus original continha código proprietário capturado do Canva, URLs AWS assinadas e dados de sessão (hoje fora do Git, na pasta `analysis/` ignorada) | `docs/v2/01-ANALISE-PONTA-A-PONTA.md`, seção 1 item 4 e seção 2.2 |

Recomendação: tratar a limpeza como P0 de segurança jurídica, conferir o histórico do Git (não só a árvore atual) com uma varredura por "canva", URLs assinadas e segredos, e decidir se os arquivos históricos de rastreabilidade devem sair do repositório público. As sessões usadas na captura devem ser invalidadas, como o próprio repo recomenda (seção 6 da análise).

## 3. O que o produto faz hoje

Stack: React 19 + Vite + TypeScript, Konva, IndexedDB; servidor `node:http` com `node:sqlite` e SSE; exportação com jsPDF, gifenc, JSZip e ExcelJS (`docs/v2/01-ANALISE-PONTA-A-PONTA.md` seção 3.1).

### 3.1 Funcionalidades por módulo (com evidência)

| Módulo | Funcionalidade | Evidência |
|---|---|---|
| Editor de design | Canvas com formas, texto, imagens, grupos, páginas, zoom, desenho livre e borracha | `apps/web/src/App.tsx`, `groups.ts`, `pages.ts`, `editor-zoom.ts`, `drawing-tools.ts`, `vector-shapes.ts` |
| Imagem | Filtros, ajustes, recorte, máscaras, estilos | `image-filters.ts`, `image-adjustments.ts`, `image-crop.ts`, `image-masks.ts`, `image-styles.ts` |
| Documentos | Formatação, busca, tabelas, importar e exportar DOCX, exportar SVG | `doc-format.ts`, `doc-search.ts`, `table.ts`, `docx-import.ts`, `docx-export.ts`, `doc-svg-export.ts` |
| Planilhas | Fórmulas (parser recursivo com PROCV, PROCX, ÍNDICE, CORRESP, SES, SOMASE, datas), gráficos, Excel e CSV | `formula.ts`, `sheet.ts`, `sheet-charts.ts`, `sheet-dates.ts`, `excel.ts`, `csv.ts` |
| Apresentações | Modo apresentação, importar e exportar PPTX | `presentation.ts`, `pptx-import.ts`, `pptx-export.ts` |
| Quadro branco | Ferramentas, conectores, dock | `whiteboard.ts`, `whiteboard-tools.ts`, `WhiteboardToolDock.tsx` |
| Vídeo | Composição, keyframes com easing, forma de onda, exportação no navegador | `video-composition.ts`, `video-export.ts`, `VideoKeyframeEasingControl.tsx`, `audio-waveform.ts` |
| Sites | Links e pré-visualização | `site-links.ts`, `site-preview-preferences.ts` |
| Exportação | PNG, SVG, PDF, GIF, QR code | `export.ts`, `svg-export.ts`, `gif-export.ts`, `qr-code.ts`, `svg-import.ts` |
| Marca | Kit de marca e revisão de marca | `brand-kit.mjs`, `brand-review.mjs`, `BrandAssistantReview.tsx` |
| Lote | Criação em lote a partir de dados | `bulk-create.mjs`, `BulkCreatePanel.tsx` |
| IA | Texto e imagem por adaptador compatível com OpenAI, com modo sandbox; contexto de marca; anexos | `apps/web/server/ai-provider.mjs`, `ai-image-provider.mjs`, `ai-brand-context.mjs`, `ai-attachments.mjs`, rotas `/api/ai/text` e `/api/ai/image` |
| Equipe | Cadastro, login, redefinição de senha, equipes, papéis, grupos, permissões, integrações, auditoria de equipe | rotas `/api/auth/*`, `/api/teams`, `/api/team-events` em `apps/web/server/index.mjs`; `TeamPermissionsSettings.tsx`, `TeamGroupsPanel.tsx`, `team-permissions-data.mjs` |
| Colaboração | Coedição por SSE com rebase próprio, presença | `apps/web/server/document-merge.mjs`, `text-merge.mjs`, `presence-state.mjs`, `sse-lifecycle.mjs` |
| Projetos | Pastas, lixeira, filtros | rotas `/api/project-folders`, `/api/documents/trash`; `project-filters.mjs` |
| Impressão | Checkout de impressão em sandbox | `PrintSandbox.tsx`, `print-sandbox.mjs`, rota `/api/print/checkout` |
| Apps | Catálogo de apps (marketplace) | `AppsMarketplace.tsx`, `apps-catalog.mjs`, `app-adapters.mjs` |
| Formato aberto | `@fuse/format`: schemas Zod, JSON Schema v1, pacote `.fuse` em zip, migração do formato antigo (219 testes) | `packages/format/src/*`, `packages/format/schema/fuse-file.v1.schema.json` |
| Design system | `@fuse/ui` com tokens, 25 componentes, testes de contraste; `@fuse/i18n` com pt-BR e en | `packages/ui`, `packages/i18n` |
| Infra local | Compose com Postgres, MinIO, Redis e Mailpit; Dockerfiles de web e API; nginx | `infra/docker/*` |
| CI | Workflows CI, E2E e Security | `.github/workflows/ci.yml`, `e2e.yml`, `security.yml` |

Testes: 295 testes do web passavam localmente no Gate 0 (`docs/v2/GATE-0-RELATORIO.md`); no piloto da FUSE, 294 passaram e 1 falhou (o de fontes que lê `analysis/`).

### 3.2 O que está no ar

Nada. Sem domínio e sem deploy. O CI real no GitHub não foi comprovado (Gate 0, pendência 1).

## 4. O que falta ou está quebrado

| # | Problema | Evidência | Gravidade |
|---|---|---|---|
| Q1 | Referências ao Canva na interface, scripts, testes e índices do repositório público | seção 2.3 | Crítica |
| Q2 | Teste que lê `analysis/` (fora do Git) falha no CI | `apps/web/tests/apps-font-crosswalk.test.mjs`; registro do piloto | Alta |
| Q3 | `App.tsx` monolítico (620 KB, cerca de 295 estados) e servidor monolítico (268 KB) | `docs/v2/01-ANALISE-PONTA-A-PONTA.md` P1 e P2; `du` no clone | Crítica para evoluir |
| Q4 | 24 dos 25 pacotes novos são só esqueletos (`src/index.ts` de 150 a 200 bytes); só `format`, `ui` e `i18n` têm código | `wc -c packages/*/src/index.ts` | Alta |
| Q5 | Coedição com rebase próprio por tipo de operação, conflitos 409 expostos | análise P3 | Alta |
| Q6 | SQLite e arquivos locais num processo só; não escala | análise P4 | Alta para SaaS, baixa para auto-hospedagem pequena |
| Q7 | `apps/web` não herda o `tsconfig.base.json` (cerca de 846 erros se herdar) | Gate 0 pendência 8 | Média |
| Q8 | `apps/web/IMPLEMENTATION-STATUS.json` com 0 bytes | Gate 0 pendência 5 | Baixa |
| Q9 | 82 caracteres perdidos (U+FFFD) em `IMPLEMENTATION-PLAN.md`, e o `IMPLEMENTATION-STATUS.json` ainda tem trechos com "?" no lugar de acentos | Gate 0 pendência 11; leitura do JSON no clone | Baixa |
| Q10 | Licença AGPL/MIT ainda "Proposta" (ADR-020) | `README.md`, seção Licenças | Alta para vender |
| Q11 | Sem cobrança, sem planos aplicados (há sinais de "premium" mas sem pagamento) | auditoria: `payments=0` | Bloqueia venda |
| Q12 | Sem `AGENTS.md` nem `CLAUDE.md` | auditoria: docs para agentes nenhum | Média (atrapalha implementação com Claude Code) |
| Q13 | Docker compose nunca subiu de verdade | Gate 0, pendência 2 | Média |
| Q14 | Testes de navegador, axe e Lighthouse não executados no CI | Gate 0, pendência 10 | Média |
| Q15 | Exportação pesada (vídeo, PDF grande) roda no navegador | análise P7 | Média |
| Q16 | Escopo gigante: 7 editores e 14 domínios; o plano v2 estima 6 ondas até a 1.0 | `docs/v2/02-PLANO-V2.md` seção 8 | Crítica para chegar ao mercado |

## 5. Pesquisa de mercado

### 5.1 Público e problema

- O Canva tinha mais de 265 milhões de usuários ativos por mês, mais de 31 milhões de pagantes e US$ 4 bilhões de receita recorrente anual no fim de 2025 (TechCrunch, 18/02/2026). A categoria é enorme e dominada.
- Dores que aparecem: preço por assento que sobe (em 2024 o Canva aumentou o plano Teams em até 300%, com reação negativa de pequenas empresas, segundo Fortune, 03/09/2024); dependência de nuvem estrangeira; recursos de marca e de lote só em planos pagos; nenhuma opção auto-hospedada.
- Nichos onde a dor é maior (inferido): agências que produzem centenas de peças por mês com a mesma marca; redes de franquias e varejo (cartazes de preço, encartes); setor público e educação (dados no Brasil, compras por licitação, preferência por software aberto).

### 5.2 Concorrentes

Preços vistos em 13/12/2026, salvo indicação.

| Nome | País | O que faz | Preço público | Ponto forte | Ponto fraco | Fonte |
|---|---|---|---|---|---|---|
| Canva | Austrália | Editor de design online completo, IA | Grátis; Pro R$ 35/mês; Pro+ R$ 49/mês por pessoa; Enterprise sob consulta | Marca, modelos, 265 milhões de usuários | Preço por pessoa, nuvem estrangeira, sem auto-hospedagem | canva.com/pt_br/precos; TechCrunch |
| Adobe Express | EUA | Editor de design online | Grátis; Teams US$ 7,99 por licença (US$ 4,99 no primeiro ano, mínimo 2); Firefly Pro US$ 19,99/mês | Integração Adobe e Firefly | Preço em dólar na página brasileira consultada | adobe.com/br/express/pricing (cópia de 08/11/2026) |
| Affinity (do Canva) | Reino Unido | Suíte desktop de foto, vetor e diagramação | Grátis desde 30/10/2025; IA paga via Canva premium | Gratuito e profissional | Desktop, não é colaborativo no navegador | petapixel.com (30/10/2025); canva.com/newsroom |
| Penpot | Espanha | Design de interface aberto, auto-hospedável | Professional US$ 0; Unlimited US$ 7 por editor/mês (teto US$ 175); Enterprise US$ 25 por membro; servidor privado US$ 50 mil/ano | Código aberto, auto-hospedagem | Focado em UI/UX, não em peças de marketing | penpot.app/pricing |
| Polotno | Internacional | SDK de editor tipo Canva para embutir em outros produtos | Licença sob consulta, "de algumas centenas a 20 a 30 mil ou mais" para grandes; IA pré-paga (remover fundo US$ 0,01) | Modelo B2B de SDK white-label | Não é produto final para o usuário | polotno.com/pricing |

Não achei editor de design brasileiro com preço público comparável; não listei para não inventar.

### 5.3 Tamanho e tendências

- Canva: US$ 4 bilhões de receita recorrente anual e mais de 265 milhões de usuários mensais no fim de 2025 (TechCrunch).
- Tendência 1: design com IA generativa vira padrão e justifica aumento de preço (Fortune, 2024).
- Tendência 2: concentração (Canva comprou a Affinity e a tornou gratuita), o que reforça a busca por alternativas abertas e auto-hospedáveis (inferido).
- Não achei número com fonte do mercado brasileiro de ferramentas de design online.

### 5.4 O que faz o cliente pagar e o que reclama

- Paga por: modelos prontos, marca aplicada automaticamente, rapidez, colaboração, exportação sem dor de cabeça para gráfica.
- Reclama de: aumentos de preço por assento (Fortune, 2024), recursos básicos atrás de paywall, dependência de conta e nuvem (inferido a partir do posicionamento do Penpot "No vendor lock-in").

### 5.5 Diferencial possível

1. **Criação em lote a partir de planilha** (já existe em `bulk-create.mjs`): cartazes de preço, cartões, certificados, posts por loja.
2. **Kit de marca com revisão automática** (já existe `brand-review.mjs`).
3. **Auto-hospedagem com dados no Brasil** e formato aberto `.fuse`: argumento forte para governo, educação e empresas com LGPD.
4. **Exportação para gráfica** (PDF/X, sangria, CMYK) prevista no plano v2, Onda 5.
5. **IA com a chave do cliente** ou modelo local: sem créditos.
6. **Preço por instalação ou por organização, não por pessoa.**

## 6. Proposta de produto

**Posicionamento:** "O estúdio de marca da sua empresa, no seu servidor: peças com a sua identidade, em lote, sem pagar por assento."

**Cliente ideal:** agência pequena ou equipe de marketing de 3 a 30 pessoas que produz muitas peças repetitivas com a mesma marca; órgão público ou escola que precisa de dados em servidor próprio.

**Recorte da v1 (recomendado):** editor de design (formas, texto, imagens, páginas), kit de marca, modelos, criação em lote por CSV/XLSX, exportação PNG/PDF/SVG, equipes e papéis. Ficam para depois: documentos, planilhas, vídeo, sites, quadro branco, marketplace de apps.

### 6.1 Planos sugeridos (a decidir)

| Plano | Preço sugerido | Lógica |
|---|---|---|
| Comunidade (auto-hospedado) | Grátis, AGPL | Gera confiança e contribuidores |
| Nuvem Equipe | R$ 149/mês por organização até 10 pessoas | Abaixo de 10 assentos de Canva Pro (R$ 35 cada) |
| Nuvem Agência | R$ 399/mês até 30 pessoas e várias marcas | Várias marcas por conta |
| Licença comercial / suporte para auto-hospedagem | a partir de R$ 990/mês ou contrato anual | Empresas que não querem AGPL ou querem SLA |
| Implantação para setor público | projeto | Instalação, treinamento, suporte |

### 6.2 Canais

- GitHub e comunidade open source (marca nova, repositório limpo).
- Conteúdo "como gerar 200 cartazes de preço a partir de uma planilha".
- Parceria com gráficas e agências.
- Setor público: atas de registro de preço e marketplaces de software (decisão comercial do Charles).

### 6.3 Funil

Demonstração online sem cadastro (documento de exemplo local-first) → cadastro na nuvem com 14 dias do plano Equipe → importar logotipo e cores (kit de marca em 2 minutos) → gerar um lote de exemplo → convite da equipe → assinatura.

## 7. Inventário completo de melhorias

| ID | Área | Melhoria | Por que importa | Prio | Esf. | Critério de pronto |
|---|---|---|---|---|---|---|
| PI-01 | Segurança | Remover "Canva" de toda a interface (`apps/web/src`), trocando por nomes próprios ("IA do estúdio", etc.) | Marca de terceiro no produto | P0 | M | `grep -ri canva apps/web/src` sem resultados fora de "canvas" |
| PI-02 | Segurança | Renomear `DreamLabPanel`/`dream-lab` para nome próprio | Nome de recurso de terceiro | P0 | P | Nenhum arquivo ou texto "Dream Lab" |
| PI-03 | Segurança | Tirar do repositório público `VISUAL-REFERENCE-INDEX.csv`, `IMPLEMENTATION-STATUS.json`, `IMPLEMENTATION-TRACEABILITY.md`, `IMPLEMENTATION-PLAN.md` e `scripts/record-*` (mover para arquivo privado) | Registro de engenharia reversa de produto de terceiro | P0 | P | Arquivos fora da árvore pública; decisão do Charles registrada |
| PI-04 | Segurança | Remover ou isolar o teste `apps-font-crosswalk` e outros que dependem de `analysis/` | CI vermelho e dependência de corpus de terceiro | P0 | P | `pnpm test` verde num clone limpo |
| PI-05 | Segurança | Varredura do histórico do Git por "canva", URLs assinadas (`X-Amz-Credential`) e segredos; reescrever histórico se achar algo sensível | O diagnóstico do repo cita esse risco | P0 | M | Relatório do gitleaks e da busca anexado ao PR |
| PI-06 | Segurança | Renomear o repositório (decisão do Charles) e atualizar referências | Nome com marca de terceiro | P0 | P | Repositório com nome novo; links atualizados |
| PI-07 | Segurança | Check de CI que barra nomes de marcas de terceiros em código e texto | Evitar regressão | P1 | P | Job falha se aparecer termo proibido |
| PI-08 | Segurança | Revisar todas as fontes e assets embutidos: só OFL, CC0 ou próprios, com manifesto de licença | Licenças de assets | P1 | M | `assets/LICENSES.md` com origem de cada arquivo |
| INF-01 | Infraestrutura | Criar `AGENTS.md` e `CLAUDE.md` com regras do monorepo (fronteiras, comandos, proibição de copiar terceiros) | Implementação com Claude Code | P0 | P | Arquivos criados e citados no README |
| INF-02 | Infraestrutura | Primeiro CI verde no GitHub | Gate 0 não comprovado | P0 | P | Workflows CI, E2E e Security verdes |
| INF-03 | Infraestrutura | Subir `docker compose` de verdade e documentar | Gate 0 não comprovado | P0 | P | Stack sobe com `--wait` e a web responde |
| INF-04 | Infraestrutura | Apagar `apps/web/IMPLEMENTATION-STATUS.json` vazio e a pasta `web/` vazia | Higiene | P1 | P | Arquivos removidos |
| INF-05 | Infraestrutura | `apps/web` herdar o `tsconfig.base.json` em etapas | Tipagem estrita | P2 | G | 0 erros com a base herdada |
| INF-06 | Infraestrutura | Servidor modular em `apps/server` (Fastify) com Postgres e S3 (MinIO), substituindo SQLite em produção | Escala e SaaS | P1 | G | Rotas atuais migradas com testes verdes |
| INF-07 | Infraestrutura | Worker de exportação (PDF grande, lote) fora do navegador | Dispositivos fracos e lote | P1 | G | Lote de 200 peças exportado no worker |
| INF-08 | Infraestrutura | Imagem Docker única para auto-hospedagem com guia de instalação em 1 página | Plano Comunidade | P1 | M | Instalação do zero em menos de 15 minutos seguindo o guia |
| INF-09 | Infraestrutura | Backup e restauração documentados (Postgres e objetos) | Clientes auto-hospedados | P2 | M | Script e teste de restauração |
| ARQ-01 | Qualidade | Extrair do `App.tsx` o editor de design para `packages/editor-design` e `editor-core` | Fundação do produto | P0 | G | Editor de design funciona a partir do pacote; testes verdes |
| ARQ-02 | Qualidade | Extrair kit de marca para `packages/brand` | Recorte v1 | P1 | M | `brand-kit.mjs` e `brand-review.mjs` no pacote com testes |
| ARQ-03 | Qualidade | Extrair criação em lote para `packages/bulk` | Recorte v1 | P1 | M | `bulk-create.mjs` no pacote, entrada CSV e XLSX |
| ARQ-04 | Qualidade | Extrair exportação para `packages/io-export` | Recorte v1 | P1 | M | PNG, SVG, PDF a partir do pacote |
| ARQ-05 | Qualidade | Extrair fórmulas para `packages/formula` (reuso no lote) | Lógica pura testada | P2 | M | Testes de fórmula no pacote |
| ARQ-06 | Qualidade | Esconder atrás de flag os editores fora da v1 (docs, planilha, vídeo, sites, quadro, apps, impressão) | Foco e menos superfície | P0 | M | Flag desligada esconde os módulos sem quebrar |
| ARQ-07 | Qualidade | Coedição com Yjs no editor de design (ADR do plano v2) | Fim dos conflitos 409 | P2 | G | Dois usuários editam offline e online sem perda |
| ARQ-08 | Qualidade | Renderer único (editor, PNG e headless iguais) | Exportação fiel | P2 | G | Diferença de golden abaixo de 0,5% |
| QUA-01 | Qualidade | Testes E2E do recorte v1 (criar, editar, marca, lote, exportar, reabrir) com Playwright no CI | Confiabilidade | P1 | M | Suíte verde no CI |
| QUA-02 | Qualidade | Rodar axe e Lighthouse no CI | Acessibilidade e desempenho | P2 | P | Jobs ativos com limites |
| QUA-03 | Qualidade | Corrigir caracteres perdidos nos documentos que ficarem públicos | Legibilidade | P3 | P | `check-encoding` sem avisos |
| PRD-01 | Produto | Biblioteca de modelos próprios (50 modelos brasileiros: oferta de varejo, post, story, certificado, cardápio) | Ativação | P1 | G | 50 modelos com licença própria |
| PRD-02 | Produto | Kit de marca obrigatório por organização (cores, fontes, logos travados) | Diferencial | P1 | M | Membro comum não sai da paleta quando a trava está ligada |
| PRD-03 | Produto | Lote com pré-visualização e correção de linhas com erro | Diferencial | P1 | M | Planilha com erro mostra a linha e não gera peça quebrada |
| PRD-04 | Produto | Exportação para gráfica: PDF com sangria, marcas de corte, CMYK | Cliente de varejo e agência | P2 | G | PDF/X-4 aprovado em validador |
| PRD-05 | Produto | Remoção de fundo local (modelo aberto ONNX/WebGPU) | Recurso mais pedido em editores (inferido) | P2 | G | 2 MP em até 2 s em GPU integrada (meta do plano v2) |
| PRD-06 | Produto | Redimensionar peça para outros formatos (post, story, banner) | Produtividade | P2 | G | Uma peça vira 3 formatos sem sobreposição |
| PRD-07 | Produto | IA com chave do cliente ou modelo local (Ollama) para texto e imagem | Diferencial sem créditos | P2 | M | Configuração por organização; sem chave, recurso escondido |
| PRD-08 | Produto | Aprovação de peças (rascunho, revisão, aprovado) | Agências | P2 | M | Fluxo com histórico |
| PRD-09 | Produto | API e CLI de renderização (`fuse render`) para gerar peças por integração | B2B e lote automático | P2 | M | CLI gera PDF de um `.fuse` sem navegador |
| PRD-10 | Produto | Publicar a especificação `.fuse` num site de documentação | Formato aberto como argumento | P2 | M | `apps/docs-site` publicado |
| VEN-01 | Vendas/cobrança | Planos por organização e cobrança recorrente em reais na nuvem | Receita | P1 | G | Assinatura em sandbox muda limites |
| VEN-02 | Vendas/cobrança | Licença comercial e contrato de suporte para auto-hospedagem | Receita B2B | P1 | P | Modelo de contrato pronto (com advogado) |
| VEN-03 | Vendas/cobrança | Decidir AGPL/MIT, DCO ou CLA (ADR-020) | Sem isso não dá para vender licença comercial | P0 | P | ADR-020 aceito |
| ONB-01 | Onboarding | Assistente de kit de marca no primeiro acesso (logo, cores, fontes) | Ativação | P1 | M | Kit criado em menos de 2 minutos |
| ONB-02 | Onboarding | Demonstração sem cadastro, local-first | Funil | P2 | M | Abre um documento de exemplo sem login |
| UX-01 | UX | Identidade visual própria (o plano v2 já pede tokens próprios); revisar telas que imitam o layout de referência | Trade dress | P0 | M | Revisão visual aprovada pelo Charles |
| UX-02 | UX | Interface 100% pt-BR pelo `@fuse/i18n`, sem textos misturados | Público brasileiro | P1 | M | Nenhum texto fixo fora dos catálogos |
| UX-03 | UX | Uso em tablet e celular para edição leve | Acesso | P3 | G | Fluxos principais em 768 px |
| LGP-01 | LGPD | Política de privacidade e termos para a nuvem | Exigência legal | P1 | M | Publicados |
| LGP-02 | LGPD | Exportar e apagar dados da organização | Direito do titular e portabilidade | P1 | M | Exportação `.fuse` em zip de todos os documentos; exclusão total |
| LGP-03 | LGPD | IA: não enviar conteúdo a provedores sem consentimento da organização; registro de chamadas sem conteúdo | Privacidade | P1 | P | Opção por organização; log sem conteúdo |
| SEG-01 | Segurança | Revisar autenticação atual (hash de senha, reset, sessões) antes de ir para a nuvem | Base de segurança | P1 | M | Revisão documentada e testes |
| SEG-02 | Segurança | Sandbox de plugins com permissões (antes de abrir marketplace) | Execução de terceiros | P3 | G | Teste de fuga do iframe falha |
| MKT-01 | Marketing/SEO | Site do produto com a marca nova e casos de uso (lote, marca, setor público) | Aquisição | P1 | M | Site publicado no domínio |
| MKT-02 | Marketing/SEO | README novo, sem histórico de paridade com terceiros | Primeira impressão no GitHub | P0 | P | README revisado |
| SUP-01 | Suporte | Documentação de usuário em pt-BR para o recorte v1 | Reduz suporte | P2 | M | 15 artigos |
| SUP-02 | Suporte | Canal de comunidade (Discussions) e de clientes (e-mail/WhatsApp) | Relacionamento | P2 | P | Canais no site |

Total: 57 itens.

## 8. Roteiro em fases

| Fase | Objetivo | Itens | Critério de saída |
|---|---|---|---|
| **0. Arrumar a casa** | Repositório público sem risco de propriedade intelectual, CI verde, regras para agentes | PI-01 a PI-06, INF-01 a INF-03, MKT-02, VEN-03, ARQ-06, UX-01 | Nenhuma marca de terceiro; CI verde num clone limpo; nome decidido |
| **1. Produto vendável mínimo** | Recorte v1 (design, marca, lote, exportação, equipe) estável e auto-hospedável | ARQ-01 a ARQ-04, INF-06 a INF-08, PRD-01 a PRD-03, ONB-01, UX-02, SEG-01, LGP-01 a LGP-03, QUA-01, PI-07, PI-08 | Uma agência piloto produz um lote real de 100 peças e exporta |
| **2. Lançamento** | Nuvem paga e licença comercial | VEN-01, VEN-02, MKT-01, ONB-02, SUP-01, SUP-02, INF-09, PRD-10 | 10 organizações pagantes ou 3 contratos de auto-hospedagem |
| **3. Crescimento** | Diferenciais e retorno dos módulos cortados | PRD-04 a PRD-09, ARQ-05, ARQ-07, ARQ-08, QUA-02, QUA-03, INF-04, INF-05, UX-03, SEG-02 | Receita recorrente cobre custos; módulos novos entram um por vez |

## 9. Plano de execução para o Claude Code

O repositório não tem `AGENTS.md` nem `CLAUDE.md`. Siga o `CONTRIBUTING.md`, o lint de fronteiras (`pnpm lint` roda `tooling/check-boundaries.mjs`) e rode `pnpm lint && pnpm typecheck && pnpm test && pnpm build` antes de cada PR. Regra absoluta: não abrir, ler nem copiar nada da pasta `analysis/` ou `visual-references/`.

### Tarefa 1: Regras para agentes
- **Objetivo:** dar ao Claude Code as regras do monorepo.
- **Fecha:** INF-01.
- **Arquivos:** `AGENTS.md`, `CLAUDE.md` (novos).
- **Aceite:** arquivos descrevem comandos, fronteiras de pacotes, licenças por pacote e a proibição de copiar produtos de terceiros.
- **Prompt para o Claude Code:**
```
Leia README.md, CONTRIBUTING.md, docs/v2/02-PLANO-V2.md (seções 1 a 3 e 10) e tooling/check-boundaries.mjs.
Crie AGENTS.md com: comandos de verificação (pnpm lint, typecheck, test, build), regra de fronteiras
(pacotes só se falam por src/index.ts), licenças por pacote (MIT em format, sdk e cli; AGPL no resto;
pacote MIT não depende de AGPL), proibição de ler analysis/ e visual-references/ e de usar nomes,
textos, ícones, cores ou layouts de produtos de terceiros, e a exigência de testes junto com cada
mudança. Crie CLAUDE.md contendo só "@AGENTS.md". Não altere código.
```

### Tarefa 2: Tirar o Canva da interface
- **Fecha:** PI-01, PI-02.
- **Arquivos:** `apps/web/src/**`, catálogos em `packages/i18n/src/catalogs`.
- **Aceite:** `grep -rniw "canva" apps/web/src` vazio (a palavra "canvas" continua).
- **Como testar:** `pnpm test`; abrir o app e navegar pelas telas de equipe, apps e IA.
- **Prompt para o Claude Code:**
```
Em apps/web/src, encontre todas as ocorrências da palavra "Canva" como marca (ignore "canvas",
"Canvas", "CanvasTool" e semelhantes). Troque por nomes próprios e neutros: "Canva IA" vira
"IA do estúdio"; "Canva Marketing", "Canva Print", "Canva Code" e "Canva Apps" viram "Marketing",
"Impressão", "Código" e "Apps"; o texto "Descubra exemplos de integrações observadas na auditoria do
Canva" vira "Descubra integrações para suas criações". Renomeie DreamLabPanel.tsx/.css e dream-lab.mjs
para LabIdeiasPanel e lab-ideias (ajuste imports e testes). Não mude comportamento. Liste no final
cada arquivo alterado e confirme com grep que não sobrou a marca.
```

### Tarefa 3: Limpeza de arquivos de pesquisa e do teste que lê `analysis/`
- **Fecha:** PI-03, PI-04, INF-04, parte de INF-02.
- **Arquivos:** `VISUAL-REFERENCE-INDEX.csv`, `IMPLEMENTATION-*`, `scripts/record-*.mjs`, `scripts/build-visual-*.mjs`, `scripts/verify-visual-contact-sheet.mjs`, `apps/web/tests/apps-font-crosswalk.test.mjs`, `apps/web/scripts/check-*` que citam a marca, `.gitignore`.
- **Passos:** só depois da aprovação do Charles (decisão registrada na descrição do PR); mover para fora da árvore pública; remover o teste que depende de `analysis/`; ajustar `package.json` que chama esses scripts.
- **Aceite:** `pnpm test` verde num clone limpo.
- **Prompt para o Claude Code:**
```
Prepare um PR que remove do repositório público os registros de pesquisa sobre produto de terceiro:
VISUAL-REFERENCE-INDEX.csv, IMPLEMENTATION-PLAN.md, IMPLEMENTATION-STATUS.json,
IMPLEMENTATION-TRACEABILITY.md, apps/web/IMPLEMENTATION-STATUS.json (vazio),
scripts/record-*.mjs, scripts/build-visual-contact-sheet.mjs, scripts/build-visual-reference-index.mjs,
scripts/verify-visual-contact-sheet.mjs, scripts/build-implementation-traceability.mjs,
scripts/recover-implementation-status-from-traceability.mjs e o teste
apps/web/tests/apps-font-crosswalk.test.mjs. Ajuste package.json, scripts de CI, check-encoding e
referências no README e docs que apontem para eles. Revise apps/web/scripts/check-*-browser.mjs que
citam a marca e troque comentários e nomes por termos neutros. Rode pnpm lint, typecheck, test e build
e mostre o resultado. Não apague nada da pasta analysis/ (ela não está no Git).
```

### Tarefa 4: Varredura do histórico
- **Fecha:** PI-05.
- **Passos:** rodar gitleaks no histórico completo e `git log -p -S "X-Amz-Credential"` e `-S "canva"` com contagem; produzir relatório; reescrita de histórico só com aprovação do Charles.
- **Prompt para o Claude Code:**
```
Sem alterar nada, faça uma varredura do histórico completo do Git: (1) gitleaks detect com o
histórico; (2) contagem de commits que adicionaram "X-Amz-Credential", "X-Amz-Signature", "canva.com"
e arquivos maiores que 5 MB. Escreva o relatório em docs/seguranca/varredura-historico.md, sem copiar
nenhum valor encontrado (só caminho, commit e tipo). Recomende se é preciso reescrever o histórico.
```

### Tarefa 5: Flag de escopo da v1
- **Fecha:** ARQ-06.
- **Arquivos:** `apps/web/src/App.tsx`, novo `apps/web/src/features.ts`.
- **Aceite:** com `VITE_FEATURES=design,brand,bulk` só aparecem esses módulos; testes atuais verdes.
- **Prompt para o Claude Code:**
```
Crie apps/web/src/features.ts que lê VITE_FEATURES (lista separada por vírgula; padrão: todos) e
exporta isEnabled(feature). Em App.tsx e no hub inicial, esconda os pontos de entrada de docs,
planilhas, apresentações, quadro branco, vídeo, sites, apps e impressão quando a flag estiver
desligada, sem remover código. Adicione testes de unidade para features.ts e um teste estático que
garante que cada entrada do hub consulta isEnabled. Rode a suíte inteira.
```

### Tarefa 6: Extrair o editor de design
- **Fecha:** ARQ-01 (primeira fatia).
- **Arquivos:** `packages/editor-core/src`, `packages/editor-design/src`, `apps/web/src/App.tsx`, `model.ts`, `groups.ts`, `pages.ts`, `canvas-navigation.ts`, `editor-zoom.ts`.
- **Passos:** mover lógica pura (modelo, seleção, grupos, páginas, zoom) para os pacotes com API pública em `index.ts`; `App.tsx` passa a importar dos pacotes; uma fatia por PR.
- **Aceite:** tamanho do `App.tsx` cai; testes verdes; lint de fronteiras ok.
- **Prompt para o Claude Code:**
```
Leia docs/v2/02-PLANO-V2.md seção 7 (mapa de migração). Primeira fatia da desmontagem do App.tsx:
mova a lógica pura de grupos (apps/web/src/groups.ts), páginas (pages.ts) e zoom (editor-zoom.ts)
para packages/editor-core, expondo funções por src/index.ts com tipos. Mova também os testes
correspondentes. Faça apps/web importar de @fuse/editor-core. Não mude comportamento. Rode pnpm lint
(fronteiras), typecheck, test e build. Informe quantas linhas saíram do apps/web.
```

### Tarefa 7: Pacote de criação em lote
- **Fecha:** ARQ-03, base de PRD-03.
- **Prompt para o Claude Code:**
```
Mova apps/web/src/bulk-create.mjs (e .d.mts) para packages/bulk em TypeScript, com API pública:
parseSource(csv|xlsx), mapFields(template, columns), generate(template, rows) -> documentos, e
validateRows que devolve erros por linha (campo vazio, imagem inexistente, texto que estoura a caixa).
Mantenha os testes existentes e acrescente testes de validação por linha. BulkCreatePanel.tsx passa a
usar o pacote e mostra os erros por linha antes de gerar.
```

### Tarefa 8: Pacote de marca
- **Fecha:** ARQ-02, base de PRD-02.
- **Prompt para o Claude Code:**
```
Mova brand-kit.mjs e brand-review.mjs para packages/brand em TypeScript, com API pública e testes.
Acrescente a opção "trava de marca" por organização: quando ligada, o seletor de cor e de fonte só
oferece itens do kit. Teste de unidade da regra e teste de componente do seletor.
```

### Tarefas seguintes
Seguir a seção 8 na ordem: servidor modular (INF-06) em PRs pequenos por grupo de rotas, worker de exportação (INF-07), E2E do recorte v1 (QUA-01), modelos (PRD-01), cobrança (VEN-01). Sempre um item do inventário por PR, com testes.

## 10. Métricas de sucesso

| Métrica | Meta |
|---|---|
| Ocorrências de marcas de terceiros no repositório público | 0 (check de CI) |
| CI verde no branch principal | 100% dos últimos 20 commits |
| Tempo para criar o kit de marca no primeiro acesso | abaixo de 2 minutos |
| Lote de 100 peças: tempo de geração e exportação | abaixo de 2 minutos no worker |
| Agências piloto usando semanalmente | 3 na Fase 1 |
| Organizações pagantes 6 meses após o lançamento | 30 (a validar) |
| Instalações auto-hospedadas ativas (telemetria opt-in) | 100 em 12 meses |

## 11. Riscos, dependências e decisões do Charles

| Decisão ou risco | Sugestão |
|---|---|
| Aprovar a limpeza de propriedade intelectual e a remoção dos registros de pesquisa do repositório público | Aprovar já; é o maior risco do projeto |
| Nome e domínio | Fuse Arte (`fusearte.com.br` e `.com` livres em 13/12/2026) ou Prancheta Aberta |
| Renomear o repositório `fusecanva` | Sim, junto com o nome novo |
| Recorte da v1 (design, marca, lote, exportação) | Recomendo aprovar; os outros editores voltam depois |
| Licença (ADR-020): AGPL/MIT, `-only` ou `-or-later`, DCO ou CLA | Para vender licença comercial, é preciso CLA ou ser o único autor |
| Nuvem própria ou só auto-hospedagem com suporte | Começar por auto-hospedagem com suporte (menos custo de infraestrutura) e uma nuvem pequena para demonstração |
| Gateway de pagamento e emissão de nota | Mesma escolha dos outros produtos FUSE |
| Risco: escopo gigante consumir meses sem receita | Recorte da v1 e critério de saída por fase |
| Risco: trade dress (layout parecido com o do concorrente) | Revisão visual própria (UX-01) antes de divulgar |
| Dependência: modelos abertos de IA e de remoção de fundo | Conferir licença de cada modelo antes de embutir |

## 12. Fontes

Consultadas em 13/12/2026, salvo indicação.
- Canva, preços no Brasil: https://www.canva.com/pt_br/precos/
- TechCrunch, "Canva gets to $4B in revenue as LLM referral traffic rises" (18/02/2026): https://techcrunch.com/2026/02/18/canva-gets-to-4b-in-revenue-as-llm-referral-traffic-rises/
- Fortune, aumento de preço do Canva Teams (03/09/2024): https://fortune.com/2024/09/03/canva-hiking-teams-subscription-prices-ai-features/
- Adobe Express, preços (cópia de 08/11/2026): https://www.adobe.com/br/express/pricing?tab=1
- Affinity gratuita: https://petapixel.com/2025/10/30/all-new-all-in-one-affinity-app-for-creative-pros-is-available-now-for-free e https://canva.com/newsroom/news/all-new-affinity
- Penpot, preços: https://penpot.app/pricing
- Polotno, preços: https://polotno.com/pricing
- Disponibilidade de domínios: ferramenta Hostinger `domains_availability_check`, 13/12/2026
- Documentos do próprio repositório: `docs/v2/01-ANALISE-PONTA-A-PONTA.md`, `docs/v2/02-PLANO-V2.md`, `docs/v2/GATE-0-RELATORIO.md`
