# Hardening de Segurança — Configurações Implementadas

Este documento descreve todas as medidas técnicas de hardening aplicadas ao repositório `jessica-rodrigues-fonoaudiologia`, suas justificativas, procedimentos de validação e instruções de rollback.

---

## 1. Cabeçalhos HTTP de Segurança (`netlify.toml`)

Todos os cabeçalhos globais são aplicados via `[[headers]]` para `for = "/*"`:

| Cabeçalho | Valor Configurado | Finalidade |
|---|---|---|
| `Content-Security-Policy` | `default-src 'self'; script-src 'self'; style-src 'self'; img-src 'self'; font-src 'self'; connect-src 'self'; frame-src 'none'; frame-ancestors 'none'; object-src 'none'; base-uri 'self'; form-action 'self'; upgrade-insecure-requests` | Restringe estritamente a origem de todos os recursos à própria origem (sem `'unsafe-inline'` e sem `'unsafe-eval'`), bloqueia enquadramento (clickjacking), plugins legados e downgrade de sub-recursos. |
| `Strict-Transport-Security` | `max-age=31536000` | Instrui navegadores a acessarem o domínio exclusivamente por HTTPS por 1 ano. `includeSubDomains` e `preload` foram omitidos propositalmente até validação prévia de todos os subdomínios do domínio em produção. |
| `X-Content-Type-Options` | `nosniff` | Impede MIME-type sniffing pelo navegador. |
| `X-Frame-Options` | `DENY` | Defesa complementar contra clickjacking para navegadores legados (em conjunto com `frame-ancestors 'none'`). |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | Evita vazamento de caminhos/parâmetros em navegações externas, enviando apenas a origem em requisições cross-origin HTTPS. |
| `Permissions-Policy` | `accelerometer=(), camera=(), geolocation=(), gyroscope=(), magnetometer=(), microphone=(), payment=(), usb=()` | Desabilita explicitamente APIs sensíveis do navegador que o site não utiliza (as sessões de Telefonoaudiologia ocorrem em ferramenta externa, não dentro deste site). |
| `Cross-Origin-Opener-Policy` | `same-origin` | Isola o contexto de navegação (tab) contra ataques cross-origin (`window.opener` / XS-Leaks). Compatível com todos os links `rel="noopener noreferrer"`. |
| `Cross-Origin-Resource-Policy` | `same-origin` | Impede que páginas de terceiros incorporem ativos estáticos do site via navegador sem afetar crawlers Open Graph server-side. |

### Decisões técnicas importantes
- **`X-XSS-Protection` removido:** Cabeçalho obsoleto e desaconselhado pela OWASP; substituído pela CSP estrita.
- **`Cross-Origin-Embedder-Policy` (COEP) não aplicado:** O site não usa `SharedArrayBuffer` nem exige `crossOriginIsolated`; ativar `require-corp` não traz benefício prático a um site institucional estático e pode dificultar futuras integrações legítimas.

---

## 2. Política CSP — Detalhamento e Plano de Manutenção

A política atual foi validada em modo **enforce** (`Content-Security-Policy`) com **0 violações** tanto na página inicial (`/`) quanto na página de erro (`/404.html`), pois:
1. Todos os scripts e folhas de estilo são gerados pelo Vite como arquivos estáticos da mesma origem (`/assets/*.js`, `/assets/*.css`).
2. Todas as fontes (`Aileron`) e imagens estão auto-hospedadas em `/fonts/` e `/brand/`.
3. Os estilos dinâmicos aplicados pelo React (`style={{ ... }}` e animações de scroll/parallax) utilizam a API CSSOM (`element.style.*`), permitida sob `style-src 'self'` sem necessidade de `'unsafe-inline'`.
4. O bloco `<script type="application/ld+json">` em `index.html` é um bloco de dados não executável, isento de bloqueio por `script-src 'self'` conforme a especificação W3C CSP3.
5. A página `public/404.html` usa folha de estilo externa dedicada (`/404.css`), evitando qualquer `<style>` inline.

### Procedimento caso novos serviços externos sejam adicionados no futuro
Se futuramente o site passar a incorporar analytics, mapas, fontes externas ou formulários de terceiros:
1. **Nunca** adicione `*`, `https:` amplo, `'unsafe-inline'` ou `'unsafe-eval'` indiscriminadamente.
2. Duplique a política em modo `Content-Security-Policy-Report-Only` em ambiente de preview (Deploy Preview da Netlify) adicionando apenas os domínios exatos exigidos pela documentação oficial do provedor.
3. Valide no DevTools do navegador a ausência de violações CSP antes de promover a diretiva para `Content-Security-Policy`.

---

## 3. Regras de Proteção na Borda e Tratamento de Erros (`netlify.toml`)

1. **Remoção do catch-all SPA (`/* -> /index.html 200`):** Como o site utiliza apenas âncoras `#id` na página raiz, a remoção do rewrite `200` faz com que a Netlify responda nativamente com HTTP `404` e entregue `/404.html` para qualquer caminho inexistente.
2. **Bloqueio explícito (`status = 404`, `force = true`) para caminhos de scanners:**
   - WordPress: `/wp-admin`, `/wp-admin/*`, `/wp-login.php`, `/wp-content/*`, `/wp-includes/*`, `/xmlrpc.php`
   - Banco/Administração/PHP: `/phpmyadmin`, `/phpmyadmin/*`, `/config.php`, `/backup.sql`
   - Arquivos ocultos/repositório: `/.env`, `/.env.local`, `/.env.production`, `/.env.development`, `/.env.staging`, `/.env.example`, `/.git`, `/.git/*`
   - Infraestrutura/Debug/Legacy: `/server-status`, `/debug`, `/debug/*`, `/vendor`, `/vendor/*`, `/cgi-bin`, `/cgi-bin/*`
3. **Proteção de SEO e cache na página 404:** `/404.html` recebe `Cache-Control: no-store`, `X-Robots-Tag: noindex, nofollow` e `<meta name="robots" content="noindex, nofollow" />`.

---

## 4. Configurações de Publicação e Cache

- **`vite.config.ts`:** `build.sourcemap = false` declarado explicitamente para impedir geração/publicação acidental de source maps.
- **`.gitignore`:** Ampliado para bloquear `.env.*` (com exceção `!.env.example`), `*.pem`, `*.key`, `*.bak`, `*.sql`, `*.log` e `Thumbs.db`.
- **`public/robots.txt`:** Criado com `User-agent: *` e `Allow: /`, preservando a indexação legítima sem expor rotas internas.
- **Políticas de cache em `netlify.toml`:**
  - `/assets/*` e `/fonts/*`: `public, max-age=31536000, immutable` (ativos com hash/versionados).
  - `/` e `/index.html`: `public, max-age=0, must-revalidate` (garante entrega imediata de novas versões).
  - `/404.html`: `no-store`.

---

## 5. Correções no Código-Fonte e DevSecOps

- **`src/sections/ContactForm.tsx`:**
  - Corrigida falha na integridade do aceite do TCLE: quando `On-line (Telefonoaudiologia)` é selecionado, o checkbox do TCLE torna-se obrigatório (`required={isOnlineModality}` + guarda em `handleSubmit`), e o texto `"Aceito."` só é incluído na mensagem se `tcleAccepted === true`.
  - Adicionadas funções de sanitização (`sanitizeText`, `sanitizeMultiline`) removendo caracteres de controle ASCII, normalizando espaços e impondo limites de tamanho compatíveis com `maxLength` nos inputs/textarea, além de `autoComplete` e `max` na data de nascimento.
- **`src/data/siteContent.ts`, `index.html`, `src/sections/About.tsx`, `src/components/layout/Footer.tsx`:**
  - Link do Currículo Lattes atualizado de `http://` para `https://lattes.cnpq.br/6864509082428945`.
- **`.github/workflows/security.yml` e `.github/dependabot.yml`:**
  - Pipeline de auditoria (`npm ci --ignore-scripts`, `npm audit --audit-level=moderate`, `npm run build`, verificação de higiene em `dist/`) e análise estática CodeQL para JavaScript/TypeScript com permissões mínimas (`permissions: {}` no escopo global).
  - Dependabot semanal configurado para `npm` e `github-actions`.

---

## 6. Inventário de Arquivos Modificados e Criados

| Arquivo | Ação | Finalidade |
|---|---|---|
| `netlify.toml` | Modificado | Cabeçalhos de segurança (CSP, HSTS, Permissions-Policy, COOP, CORP), remoção de `X-XSS-Protection` e do catch-all `200`, bloqueios `404` forçados para scanners e `Cache-Control`. |
| `vite.config.ts` | Modificado | Declaração explícita de `build: { sourcemap: false }`. |
| `.gitignore` | Modificado | Proteção contra commit acidental de `.env.*`, chaves privadas, backups e logs. |
| `src/sections/ContactForm.tsx` | Modificado | Integridade do aceite TCLE em atendimentos on-line, sanitização e limites de entrada (`maxLength`, `autoComplete`, `max`). |
| `src/data/siteContent.ts` | Modificado | Migração do link do Lattes para HTTPS. |
| `index.html` | Modificado | Migração do `sameAs` do Lattes (JSON-LD) para HTTPS. |
| `src/sections/About.tsx` | Modificado | Atualização do rótulo do link do Lattes para HTTPS. |
| `src/components/layout/Footer.tsx` | Modificado | Atualização do rótulo do link do Lattes para HTTPS. |
| `public/robots.txt` | Criado | Diretivas públicas de rastreamento legítimo. |
| `public/404.html` | Criado | Página institucional de erro 404 com `noindex, nofollow` e compatível com CSP estrita. |
| `public/404.css` | Criado | Estilos externos da página 404 (zero inline styles). |
| `.github/workflows/security.yml` | Criado | Workflow CI de auditoria npm, higiene de `dist/` e CodeQL. |
| `.github/dependabot.yml` | Criado | Atualizações semanais automatizadas para `npm` e `github-actions`. |
| `docs/security/*.md` | Criados | Documentação completa de auditoria, hardening, checklist e deploy. |

---

## 7. Procedimentos de Validação

### Validação local (antes de publicar)
```bash
npm ci --ignore-scripts
npm audit --audit-level=moderate
npm run build
```
Verifique em `dist/` a presença de `index.html`, `404.html`, `404.css`, `robots.txt` e a ausência de arquivos `.map`, `.env*`, `.git`, `.sql` ou `design_system.html`.

### Validação pós-deploy (substitua `SEU_DOMINIO`)
```bash
# 1. Conferir cabeçalhos de segurança na home
curl -sSI https://SEU_DOMINIO/

# 2. Conferir robots.txt (esperado: HTTP 200)
curl -sSI https://SEU_DOMINIO/robots.txt

# 3. Conferir bloqueio 404 + noindex para caminhos de varredura
curl -sSI "https://SEU_DOMINIO/wp-admin/install.php?step=1"
curl -sSI https://SEU_DOMINIO/wp-login.php
curl -sSI https://SEU_DOMINIO/.env
curl -sSI https://SEU_DOMINIO/.git/config

# 4. Conferir redirecionamento HTTP -> HTTPS (esperado: HTTP 301)
curl -sSI http://SEU_DOMINIO/
```

---

## 8. Procedimentos de Rollback

Todas as alterações são versionadas no Git e reversíveis sem impacto em dados (não há banco de dados nem migrações):

1. **Rollback imediato em produção (Netlify):** No painel da Netlify em **Deploys**, selecione o deploy estável anterior e clique em **Publish deploy** (reversão instantânea na CDN, sem novo build).
2. **Rollback parcial da CSP (caso algum recurso externo futuro seja bloqueado):** Em `netlify.toml`, renomeie temporariamente `Content-Security-Policy` para `Content-Security-Policy-Report-Only`, faça o diagnóstico via DevTools e reative após ajustar a diretiva mínima necessária.
3. **Rollback via Git:** Utilize `git revert <commit-hash>` na branch principal (nunca reescreva histórico com `push --force` em `main`).
