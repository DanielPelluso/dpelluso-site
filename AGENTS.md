# AGENTS.md — dpelluso-site

Memória técnica permanente do site **dpelluso.com.br**. Leia este arquivo antes de qualquer alteração e atualize-o quando uma decisão importante for tomada.

---

## 1. Objetivo

Site institucional da **DPelluso** (página raiz), com seções dos apps **Controle Pro** e **TimeRank**, hospedagem das **políticas LGPD** (5 URLs oficiais — inclui a genérica do site) e **download do setup** do Controle Pro. Futuras versões web dos apps (Flutter web) vão para `/timerank` e `/controlepro`.

**URLs oficiais (usar sempre estas — sem `.html`, com barra no final servida pelo Pages):**

| Página | URL |
|---|---|
| Política genérica (site/AdSense) | `https://dpelluso.com.br/politica-de-privacidade` |
| Política TimeRank | `https://dpelluso.com.br/timerank/politica-de-privacidade` |
| Termos TimeRank | `https://dpelluso.com.br/timerank/termo-de-uso` |
| Política Controle Pro | `https://dpelluso.com.br/controlepro/politica-de-privacidade` |
| Termos Controle Pro | `https://dpelluso.com.br/controlepro/termo-de-uso` |
| Setup Controle Pro | `https://dpelluso.com.br/downloads/ControlePro-Setup-1.0.0.exe` |

## 2. Infraestrutura

- **Hospedagem:** Cloudflare Pages, projeto `dpelluso-site`, production branch `main`, deploy via `npx wrangler pages deploy .` (env User `CLOUDFLARE_API_TOKEN` — **nunca commitar**).
- **Domínio:** apex `dpelluso.com.br` (zona Cloudflare); `www` → apex (Redirect Rule 301).
- **DNS/Email Routing:** zona Cloudflare de `dpelluso.com.br` (o mesmo projeto que recebe os e-mails de `timerank@`/`controlepro@`).
- **Repo GitHub:** `DanielPelluso/dpelluso-site` (público).
- **Estilo:** HTML estático puro (sem build), visual consistente com as políticas — navy `#00235D`, fonte system-ui.
- **`_redirects`:** hoje só os **301 legados** `/futrank` → `/timerank` (prefixos diferentes, sem loop). Wildcards SPA virão com o Flutter web futuro; as 4 políticas são arquivos estáticos com precedência natural.

## 3. Pendências

- [x] ~~**Deploy Fase S (26/11/2026):** commit em `main` + `wrangler pages deploy` das páginas novas (home, `/controlepro/`, `/apps/timerank/`, `/contato/`, `robots.txt`, `sitemap.xml`).~~ **FEITO (26/11/2026):** commit `8aabae0` + deploy — 11 URLs validadas em 200 (raiz, 4 seções novas, robots, sitemap, 4 políticas).
- [ ] **Usuário (só após o deploy — já publicado):** desligar **Auto Ads** no console do AdSense e solicitar **revisão manual** (unidades manuais já no ar em home, `/controlepro/`, `/apps/timerank/` e `/contato/`).
- [ ] **AdMob:** usuário precisa atualizar a URL da política de privacidade dos 2 apps (Controle Pro e TimeRank) para as URLs novas acima. Até lá, `github.io/politicas-apps` continua no ar **de propósito** — **não remover/redirecionar** o repo `politicas-apps` sem combinar.
- [ ] **Play Store:** idem, campo de política de privacidade nos listings.
- [ ] **Flutter web** em `/timerank` e `/controlepro` (próxima fase; build com `base href` da seção).
- [ ] **Logo DPelluso** na página institucional (usuário vai criar; hoje é placeholder textual).
- [x] ~~Atualizar seed `app_config.privacy_policy_url` do TimeRank e `AboutLinks` para as URLs novas.~~ **FEITO (03/11/2026):** migration `20261103000001` aplicada no banco + `AboutLinks` = `dpelluso.com.br/timerank/...`.

## 4. Regras

1. **Nunca commitar** tokens (`CLOUDFLARE_API_TOKEN`, GitHub PAT, etc.) — só em env vars User/CI.
2. Conteúdo das políticas é **texto jurídico do usuário**; alterações de redação só com aprovação dele.
3. Manter URLs canônicas estáveis (AdMob/Play/`app_policies.dart`/`AboutLinks` apontam para elas).
4. Setup novo do Controle Pro: substituir em `downloads/`, atualizar tamanho e versão no botão do `/apps/controlepro/index.html` (landing; `/controlepro/` é o shell do app via Worker `controlepro-proxy` e não pode recebê-la) e versionar no nome do arquivo se o usuário pedir.
5. Deploy = commit em `main` + `wrangler pages deploy`. Conferir as 4 URLs + raiz depois de cada deploy.

## 5. Comandos

```powershell
# Deploy
npx wrangler pages deploy . --project-name dpelluso-site --branch main

# Status do projeto
npx wrangler pages project list
```

## 6. Histórico de decisões

- **2026-11-02:**-site nasce em Cloudflare Pages (não Google Sites — este não hospeda Flutter web em subpaths). Repo novo `dpelluso-site`. Políticas migradas do `politicas-apps` (GitHub Pages); termo de uso do TimeRank **criado** (não existia). Setup (18,7 MB) hospedado no próprio Pages (limite 25 MiB). `github.io` mantido vivo até atualizar AdMob/Play.
- **2026-11-03:** rename FutRank → TimeRank no site inteiro (textos, e-mails `timerank@`, pasta `futrank/` → `timerank/`) + 301 `/futrank/*` → `/timerank/*` em `_redirects` (commit `8c46b83`, deployado e validado: 3 URLs novas 200, 3 antigas 301).
- **2026-11-13:** **AdSense/verificação do domínio (decisão 141 — site):** `ads.txt` criado na raiz (`google.com, pub-2846999130163437, DIRECT, f08c47fec0942fa0` — opção 2 do painel AdSense, cobre o domínio todo) + página genérica **`/politica-de-privacidade/`** (sem citar apps; foco AdSense/cookies; e-mail `suportepelluso@gmail.com`) linkada no rodapé da home. Snippet AdSense (opção 1) já existia só em `/timerank/`. `/controlepro/` continua sem snippet — quando quiser anúncios lá, adicionar snippet + unidade nesse repo.
- **2026-11-26:** **Fase S do plano integrado (AdSense/SEO):** (1) home enriquecida — `<h1>` no header, seção Contato com os 2 e-mails oficiais, link `/contato/` no rodapé; (2) landing **`/controlepro/`** reescrita — grid de 8 recursos reais, tabela Free vs Premium (3 usuários/100 produtos + anúncios vs ilimitado/sem anúncios, fonte: seeds `fase3_plans` + `fase92_plan_has_ads`), FAQ (6 itens), canonical/og; (3) **landing TimeRank criada em `/apps/timerank/`** (`/timerank/` é o shell do app Flutter e não pode recebê-la) — CTAs Play + web, 6 recursos, Free vs Premium (3 peladas/10 partidas por dia vs ilimitado; fonte: `item18c_monetization_backend`), FAQ, canonical/og; home passa a apontar o card TimeRank para lá; (4) **`/contato/`** criada (e-mails `controlepro@`/`timerank@` + documentos); (5) **SEO** — `robots.txt` (disallow no shell `/timerank/` com `Allow` nas 2 políticas estáticas; `Sitemap:` no fim) + `sitemap.xml` (9 URLs, sem o shell) + canonical/og em todas as páginas públicas; (6) **unidades manuais `<ins>`** (slot `4914358167`) em home, `/controlepro/`, `/apps/timerank/` e `/contato/` — o snippet do `/controlepro/` que estava pendente foi incluído. E-mail `suportepelluso@gmail.com` → `controlepro@dpelluso.com.br` na política (mesma data, no repo do Controle Pro). **Deploy pendente** (ver §5) + desligar Auto Ads e pedir revisão no console (§3).
- **2026-11-26:** **Fase 6 — reversão 1.0.0 e landing movida para `/apps/controlepro/`:** descoberto que o Worker `controlepro-proxy` (rotas `/controlepro/*`, desde 06/11) serve o app Flutter e **sombreava** a landing e as políticas deste repo em produção (só a URL de deployment as mostrava; a validação da Fase S checou status 200, não conteúdo). Landing movida `controlepro/index.html` → **`apps/controlepro/index.html`** (mesmo padrão do TimeRank em `/apps/timerank/`), canonical/og → `/apps/controlepro/`, links atualizados na home ("Conhecer"), no rodapé de `/contato/` e no `sitemap.xml`. Setup novo **`ControlePro-Setup-1.0.0.exe`** (23,4 MB) em `downloads/` (o `1.0.1` foi removido) + botão/versão 1.0.0 na landing + `app_config.download_link` do app atualizado no banco. Políticas em `controlepro/` deste repo continuam sombreadas — as vivas são as do app (`controle_pro/web/`, e-mail correto); redeploy do `controlepro-web` (26/11) levou e-mail certo, snippet AdSense e WebUpdateGate ao ar. Deploy validado: `/apps/controlepro/` 200 com botão 1.0.0, `/controlepro/` continua sendo o app.
- **2026-12-04:** **app-ads.txt (AdMob):** arquivo criado na raiz com o mesmo conteúdo do `ads.txt` (`google.com, pub-2846999130163437, DIRECT, f08c47fec0942fa0`) para validação do **AdMob** em `https://dpelluso.com.br/app-ads.txt` (o `ads.txt` do AdSense já estava no ar desde a decisão 141). Commit `4208189` + deploy — as 2 URLs validadas em 200 com conteúdo exato. Obs.: rotas inexistentes caem no fallback da home (200 com index.html) — sempre testar o conteúdo, não só o status.
