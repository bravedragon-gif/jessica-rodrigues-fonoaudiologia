# Auditoria de Segurança — Site Institucional Fga. Me. Jéssica Alves Rodrigues

**Data da auditoria:** 03/12/2026  
**Branch auditada:** `feat/ajustes-visuais-e-fotos`  
**Repositório:** `jessica-rodrigues-fonoaudiologia`  
**Escopo:** Código-fonte, dependências, histórico Git, processo de build, configuração de publicação e camada de entrega estática (Netlify).

---

## 1. Resumo Executivo

Este documento apresenta o resultado da auditoria de segurança (AppSec / DevSecOps / OWASP) realizada no site institucional estático da **Fga. Me. Jéssica Alves Rodrigues (CRFa 5-13805)**.

### Contextualização dos logs de acesso
As requisições recentemente observadas em logs (`/wp-admin/install.php?step=1`, `/wp-login.php`, `/robots.txt`) correspondem ao padrão clássico de **varreduras automatizadas oportunistas** voltadas à detecção de instalações WordPress e reconhecimento inicial. **Não há evidência de comprometimento do projeto**, visto que o site é 100% estático (React/Vite) e não executa PHP, WordPress, banco de dados ou painel administrativo.

### Achados principais e postura
- **Vulnerabilidades CRÍTICAS ou ALTAS encontradas:** **0**.
- **Segredos, credenciais ou chaves privadas expostas (código ou histórico Git):** **0**.
- **Vulnerabilidades conhecidas em dependências (`npm audit`):** **0** (154 pacotes analisados; lockfile íntegro).
- **Vulnerabilidades MÉDIAS identificadas (4):** ausência de `Content-Security-Policy` (CSP); regra catch-all `/* -> /index.html (200)` mascarando rotas inexistentes e varreduras; ausência de cabeçalhos modernos (`Strict-Transport-Security`, `Permissions-Policy`, `COOP`, `CORP`) combinada ao cabeçalho obsoleto `X-XSS-Protection`; e inconsistência na integridade do registro de aceite do TCLE no formulário de pré-agendamento on-line.
- **Vulnerabilidades BAIXAS identificadas (5):** link externo em HTTP (`http://lattes.cnpq.br/...`), ausência de limites de tamanho e sanitização de entrada antes de compor a URL do WhatsApp, ausência de `robots.txt`, ausência de `sourcemap: false` explícito e `.gitignore` incompleto para variantes `.env.*`/chaves, e ausência de pipeline DevSecOps/Dependabot.
- **Achados INFORMATIVOS (2):** dependências diretas não importadas (`clsx`, `tailwind-merge`) e arquivos auxiliares/ativos não referenciados; limitações de WAF/Rate Limiting gerenciados nos planos não-Enterprise da Netlify.

Todas as correções locais de baixo risco e compatíveis com a arquitetura foram implementadas e validadas em build de produção e navegador headless (Microsoft Edge / Chromium).

---

## 2. Arquitetura Identificada

| Componente | Evidência no Repositório | Detalhes |
|---|---|---|
| **Tipo de aplicação** | `src/App.tsx`, `package.json` | Site estático de página única (navegação exclusiva por âncoras `#id`, sem roteador client-side) |
| **Frontend** | `package.json` | React `19.3.1`, React DOM `19.3.1`, TypeScript `~7.0.2`, Tailwind CSS `3.4.17`, `lucide-react` `1.72.0` |
| **Build & Bundler** | `vite.config.ts`, `package.json` | Vite `8.3.6` (`tsc -b && vite build`), saída em `dist/` |
| **Gerenciador de pacotes** | `package-lock.json` | `npm` (lockfile v3; 155 registros com `integrity` SHA-512 e origem exclusiva `registry.npmjs.org`) |
| **Hospedagem** | `netlify.toml` | Netlify (`command = "npm run build"`, `publish = "dist"`) |
| **Versionamento** | `.git/config` | GitHub (`bravedragon-gif/jessica-rodrigues-fonoaudiologia`) |
| **Scripts / CDNs de terceiros** | `index.html`, `src/` | **Nenhum** (0 analytics, 0 pixels, 0 CDNs externos) |
| **Fontes e imagens** | `public/fonts/`, `public/brand/` | 100% auto-hospedadas (`Aileron` `.otf`, SVGs limpos sem scripts, PNGs e JPGs locais) |
| **Integrações / APIs** | `src/sections/ContactForm.tsx` | Nenhuma chamada `fetch`/XHR/WebSocket; formulário gera link `https://wa.me/5561998819704?text=...` no cliente |
| **Variáveis de ambiente** | Repositório completo | Nenhuma utilizada (sem `.env` ou `import.meta.env`) |

---

## 3. Superfície de Ataque

Por tratar-se de uma aplicação estática entregue por CDN sem backend, banco de dados, autenticação ou APIs próprias, a superfície de ataque concentra-se em:

1. **Camada de entrega HTTP / Borda (Netlify):** ausência ou fraqueza de cabeçalhos de segurança (clickjacking, MIME sniffing, ausência de CSP/HSTS), soft-404 em varreduras automatizadas e exaustão de banda/requisições por bots.
2. **Camada client-side (DOM / Formulário / Links externos):** injeção ou degradação na montagem da URL do WhatsApp, integridade do consentimento LGPD/CFFa nº 580/2020, links externos em HTTP claro e segurança de `target="_blank"`.
3. **Cadeia de suprimentos (npm / Build / GitHub):** comprometimento de dependências de build ou produção, publicação acidental de arquivos sensíveis ou source maps, e pipelines CI/CD com permissões excessivas.

### Verificações com resultado limpo (sem vulnerabilidades encontradas)
- **Exposição de segredos:** nenhuma credencial, token, senha, chave privada ou `.env` no código ou no histórico completo do Git. Os dados públicos presentes (`CRFa 5-13805`, telefone comercial WhatsApp, endereço do consultório, Instagram e Lattes) são informações institucionais intencionalmente públicas.
- **XSS / DOM inseguro:** zero ocorrências de `dangerouslySetInnerHTML`, `innerHTML`, `outerHTML`, `document.write`, `eval()`, `new Function()`, manipulação insegura de `window.location`/query params, `localStorage`, `sessionStorage`, `document.cookie` ou `console.*` em `src/`.
- **SVGs estáticos (`public/brand/*.svg`):** todos os 5 arquivos SVG foram inspecionados e não contêm `<script>`, event handlers (`onload`/`onerror`), `foreignObject` ou referências externas.
- **Links `target="_blank"`:** todos os 9 links externos em `src/` e o `window.open` do formulário já utilizam `noopener,noreferrer`.
- **Dependências (`npm audit`):** 0 vulnerabilidades conhecidas; único pacote com `hasInstallScript` no lockfile é `fsevents` (opcional exclusivo macOS).

---

## 4. Vulnerabilidades e Achados (Classificação de Riscos)

Critérios adotados: diferenciação explícita entre **vulnerabilidades comprovadas**, **riscos preventivos (defesa em profundidade)** e **achados informativos**.

---

### SEC-01 — Ausência de política `Content-Security-Policy` (CSP)
- **Tipo:** Risco preventivo / defesa em profundidade comprovadamente ausente
- **Arquivo e linha:** `netlify.toml` (linhas 10–16 na configuração original)
- **Descrição técnica:** O servidor de publicação não enviava cabeçalho `Content-Security-Policy`, deixando o navegador sem restrições declarativas sobre origens autorizadas para scripts, estilos, fontes, imagens, conexões e enquadramento (`frame-ancestors`).
- **Evidência encontrada:** Bloco `[[headers]]` original continha apenas `X-Frame-Options`, `X-XSS-Protection`, `X-Content-Type-Options` e `Referrer-Policy`.
- **Impacto potencial:** Em caso de futura regressão XSS ou comprometimento de pacote na cadeia de suprimentos, scripts maliciosos poderiam executar livremente ou exfiltrar dados preenchidos no formulário de pré-agendamento (dados pessoais/saúde).
- **Probabilidade de exploração:** Baixa (atualmente não há vetor XSS comprovado), porém de impacto relevante pela natureza clínica do site.
- **Classificação de severidade:** **MÉDIA**
- **Correção implementada:** Implementada CSP estrita em `netlify.toml` sem `'unsafe-inline'` e sem `'unsafe-eval'`: `default-src 'self'; script-src 'self'; style-src 'self'; img-src 'self'; font-src 'self'; connect-src 'self'; frame-src 'none'; frame-ancestors 'none'; object-src 'none'; base-uri 'self'; form-action 'self'; upgrade-insecure-requests`. Validada com 0 violações em navegador Chromium headless.
- **Referência técnica:** OWASP ASVS v4.0 (V14.4.3), OWASP Cheat Sheet — Content Security Policy, W3C CSP Level 3.
- **Risco residual:** Baixo. A aplicação efetiva depende da publicação do `netlify.toml` na Netlify; eventuais integrações futuras de terceiros exigirão revisão controlada da política.
- **Situação atual:** **Corrigida localmente (aguarda publicação em produção)**.

---

### SEC-02 — Fallback SPA catch-all (`/* -> /index.html 200`) mascarando caminhos inexistentes e varreduras
- **Tipo:** Vulnerabilidade de configuração comprovada
- **Arquivo e linha:** `netlify.toml` (linhas 5–8 na configuração original)
- **Descrição técnica:** O arquivo `netlify.toml` reescrevia toda e qualquer rota inexistente para `/index.html` com status HTTP `200`, embora o site não possua roteamento client-side baseado em pathname (navegação feita apenas por âncoras `#`).
- **Evidência encontrada:** `[[redirects]] from = "/*" to = "/index.html" status = 200`.
- **Impacto potencial:** Sondas automatizadas (`/wp-admin/*`, `/wp-login.php`, `/.env`, `/phpmyadmin/*`) receberiam HTTP `200` com conteúdo HTML completo (soft-404), distorcendo logs de monitoramento, incentivando novas tentativas de scanners e podendo gerar indexação duplicada prejudicial ao SEO.
- **Probabilidade de exploração:** Alta (varreduras automatizadas já observadas em produção).
- **Classificação de severidade:** **MÉDIA**
- **Correção implementada:** Removido o catch-all `200`; criada página estática `public/404.html` (com `public/404.css` externo, sem inline styles e com `<meta name="robots" content="noindex, nofollow">`) e adicionadas regras explícitas `[[redirects]]` com `status = 404` e `force = true` na borda da Netlify para 24 padrões de caminhos de scanners incompatíveis com o projeto, além de `X-Robots-Tag: noindex, nofollow` e `Cache-Control: no-store` em `/404.html`.
- **Referência técnica:** OWASP Web Security Testing Guide (WSTG-CONF-04), Documentação oficial Netlify Redirects & Custom 404.
- **Risco residual:** Baixo (bots ainda podem gerar tráfego HTTP 404, mitigável adicionalmente com rate limiting/WAF em borda quando disponível).
- **Situação atual:** **Corrigida localmente (aguarda publicação em produção)**.

---

### SEC-03 — Cabeçalhos HTTP de segurança incompletos e presença de cabeçalho obsoleto (`X-XSS-Protection`)
- **Tipo:** Vulnerabilidade de configuração comprovada
- **Arquivo e linha:** `netlify.toml` (linhas 10–16 na configuração original)
- **Descrição técnica:** Faltavam `Strict-Transport-Security` (HSTS), `Permissions-Policy`, `Cross-Origin-Opener-Policy` (COOP) e `Cross-Origin-Resource-Policy` (CORP), enquanto o cabeçalho obsoleto `X-XSS-Protection = "1; mode=block"` estava habilitado.
- **Evidência encontrada:** Linha 14 do `netlify.toml` original: `X-XSS-Protection = "1; mode=block"`.
- **Impacto potencial:** Ausência de proteção HSTS contra downgrade SSL/TLS, exposição desnecessária de APIs do navegador (câmera, microfone, geolocalização, etc.), ausência de isolamento de contexto cross-origin e dependência de mecanismo obsoleto descontinuado pela OWASP.
- **Probabilidade de exploração:** Baixa a Média (especialmente downgrade HTTP->HTTPS em redes públicas sem HSTS).
- **Classificação de severidade:** **MÉDIA**
- **Correção implementada:** Removido `X-XSS-Protection`; adicionados `Strict-Transport-Security = "max-age=31536000"` (sem `includeSubDomains`/`preload` por cautela até validação de subdomínios), `Permissions-Policy`, `Cross-Origin-Opener-Policy = "same-origin"` e `Cross-Origin-Resource-Policy = "same-origin"`, além de `Cache-Control` adequado por rota.
- **Referência técnica:** OWASP Secure Headers Project (OSHP), RFC 6797 (HSTS).
- **Risco residual:** Baixo (HSTS somente tem efeito após publicação sobre HTTPS; `includeSubDomains`/`preload` seguem pendentes de validação de domínio).
- **Situação atual:** **Corrigida localmente (aguarda publicação em produção)**.

---

### SEC-04 — Integridade falha no registro de aceite do TCLE para Telefonoaudiologia
- **Tipo:** Vulnerabilidade funcional/conformidade comprovada (integridade de consentimento)
- **Arquivo e linha:** `src/sections/ContactForm.tsx` (linhas 100–102 e 628–634 no código original)
- **Descrição técnica:** A condição `modality === 'On-line (Telefonoaudiologia)' || tcleAccepted` inseria automaticamente a declaração `"Termo Telefonoaudiologia (CFFa nº 580/2020): Aceito."` na mensagem do WhatsApp sempre que a modalidade on-line era escolhida, mesmo com o checkbox do TCLE **desmarcado** (`tcleAccepted === false`).
- **Evidência encontrada:** Linhas 100–102 de `src/sections/ContactForm.tsx` (antes da correção) e ausência do atributo `required` condicional no checkbox da linha 629.
- **Impacto potencial:** Geração de falsa evidência de consentimento livre e esclarecido em atendimentos de Telefonoaudiologia (impacto regulatório/ético perante Resolução CFFa nº 580/2020 e LGPD).
- **Probabilidade de exploração:** Média (ocorre acidentalmente para qualquer visitante que selecione modalidade on-line sem marcar o checkbox).
- **Classificação de severidade:** **MÉDIA**
- **Correção implementada:** O checkbox do TCLE agora recebe `required={isOnlineModality}`, o `handleSubmit` bloqueia envio quando `isOnlineModality && !tcleAccepted`, e a mensagem enviada ao WhatsApp só inclui `"Aceito."` quando `tcleAccepted === true`.
- **Referência técnica:** Resolução CFFa nº 580/2020; LGPD (Lei nº 13.709/2018, art. 7º e art. 8º); OWASP Top 10 A04:2021 (Insecure Design).
- **Risco residual:** Baixo (como o envio é via cliente WhatsApp, o usuário sempre pode editar o texto manualmente no próprio aplicativo antes de disparar a mensagem — limitação inerente à arquitetura sem backend, devendo o TCLE formal ser confirmado pela profissional na consulta).
- **Situação atual:** **Corrigida localmente e validada via teste automatizado**.

---

### SEC-05 — Link externo em HTTP sem criptografia (`http://lattes.cnpq.br/...`)
- **Tipo:** Vulnerabilidade comprovada de transporte inseguro em link de saída
- **Arquivo e linha:** `src/data/siteContent.ts` (linha 9), `index.html` (linha 39), `src/sections/About.tsx` (linha 175), `src/components/layout/Footer.tsx` (linha 137)
- **Descrição técnica:** O endereço do Currículo Lattes estava configurado com `http://` em texto claro tanto nos links clicáveis quanto nos dados estruturados JSON-LD (`sameAs`).
- **Evidência encontrada:** `lattesUrl: 'http://lattes.cnpq.br/6864509082428945'`.
- **Impacto potencial:** Exposição da navegação de saída do visitante a interceptação ou redirecionamento malicioso (MitM) em redes inseguras antes do eventual upgrade pelo servidor de destino.
- **Probabilidade de exploração:** Baixa.
- **Classificação de severidade:** **BAIXA**
- **Correção implementada:** Migrado para `https://lattes.cnpq.br/6864509082428945` em todos os quatro arquivos.
- **Referência técnica:** OWASP Transport Layer Security Cheat Sheet.
- **Risco residual:** Nulo no escopo deste repositório.
- **Situação atual:** **Corrigida localmente e validada**.

---

### SEC-06 — Ausência de limites de tamanho e sanitização de entrada no formulário de pré-agendamento
- **Tipo:** Vulnerabilidade comprovada de validação de entrada client-side
- **Arquivo e linha:** `src/sections/ContactForm.tsx` (linhas 63–111 e 314–547 no código original)
- **Descrição técnica:** Os campos de texto do formulário não definiam `maxLength` nem removiam caracteres de controle ASCII antes de montar e codificar a URL `https://wa.me/...`.
- **Evidência encontrada:** `<input>` e `<textarea>` sem `maxLength` e interpolação direta dos estados na string `whatsappUrl`.
- **Impacto potencial:** Colagem acidental ou maliciosa de grandes volumes de texto pode exceder limites de URL de navegadores/WhatsApp (truncamento ou falha na abertura) e caracteres de controle podem corromper a mensagem.
- **Probabilidade de exploração:** Baixa.
- **Classificação de severidade:** **BAIXA**
- **Correção implementada:** Adicionadas funções `sanitizeText` e `sanitizeMultiline` (remoção de caracteres de controle, normalização, `trim()` e corte por limite), atributo `maxLength` em todos os campos de texto, `max={todayIso}` em `birthDate` e atributos `autoComplete` apropriados.
- **Referência técnica:** OWASP Input Validation Cheat Sheet.
- **Risco residual:** Muito baixo.
- **Situação atual:** **Corrigida localmente e validada via teste automatizado**.

---

### SEC-07 — Ausência de arquivo `robots.txt`
- **Tipo:** Deficiência comprovada de configuração de publicação/SEO
- **Arquivo e linha:** `public/robots.txt` (inexistente)
- **Descrição técnica:** Não havia arquivo `robots.txt` em `public/`. Em conjunto com o antigo catch-all SPA, requisições a `/robots.txt` (registradas nos logs relatados) recebiam HTML em vez de diretivas válidas `text/plain`.
- **Evidência encontrada:** Ausência de `robots.txt` em `public/` e `dist/`.
- **Impacto potencial:** Rastreamento subótimo por mecanismos de busca e registros de erro/soft-404 desnecessários nos logs.
- **Probabilidade de exploração:** Alta (rastreamento contínuo por crawlers legítimos e automatizados).
- **Classificação de severidade:** **BAIXA**
- **Correção implementada:** Criado `public/robots.txt` com `User-agent: *` e `Allow: /`, preservando integralmente a indexação pública sem expor caminhos internos.
- **Referência técnica:** RFC 9309 (Robots Exclusion Protocol).
- **Risco residual:** Nulo (observação: `robots.txt` não é controle de acesso).
- **Situação atual:** **Corrigida localmente e validada**.

---

### SEC-08 — `sourcemap: false` implícito no Vite e `.gitignore` restrito
- **Tipo:** Risco preventivo / higiene de build e repositório
- **Arquivo e linha:** `vite.config.ts` (linhas 1–6) e `.gitignore` (linhas 1–6)
- **Descrição técnica:** `vite.config.ts` dependia do valor padrão implícito de `build.sourcemap`; `.gitignore` ignorava apenas `.env` e `*.local`, sem cobrir explicitamente `.env.*`, `*.pem`, `*.key`, `*.sql`, `*.bak` e logs.
- **Evidência encontrada:** Leitura direta de `vite.config.ts` e `.gitignore`.
- **Impacto potencial:** Regressão futura gerando source maps em produção (expondo código original) ou commit acidental de arquivos `.env.production`, dumps ou chaves privadas.
- **Probabilidade de exploração:** Baixa.
- **Classificação de severidade:** **BAIXA**
- **Correção implementada:** Declarado explicitamente `build: { sourcemap: false }` em `vite.config.ts` e ampliado `.gitignore` preservando `!.env.example`.
- **Referência técnica:** OWASP ASVS v4.0 (V14.2 — Build & Deployment).
- **Risco residual:** Muito baixo.
- **Situação atual:** **Corrigida localmente e validada**.

---

### SEC-09 — Ausência de automação DevSecOps no GitHub (CI de auditoria, SAST e Dependabot)
- **Tipo:** Risco preventivo de manutenção contínua
- **Arquivo e linha:** `.github/workflows/` e `.github/dependabot.yml` (inexistentes)
- **Descrição técnica:** O repositório não possuía verificações automatizadas em Pull Requests/pushes nem monitoramento recorrente de vulnerabilidades em dependências npm e GitHub Actions.
- **Evidência encontrada:** Ausência do diretório `.github/`.
- **Impacto potencial:** Dependências vulneráveis ou arquivos proibidos em `dist/` poderiam passar despercebidos em futuras alterações.
- **Probabilidade de exploração:** Baixa a Média ao longo do ciclo de vida do projeto.
- **Classificação de severidade:** **BAIXA**
- **Correção implementada:** Criados `.github/dependabot.yml` (npm e github-actions) e `.github/workflows/security.yml` com permissões mínimas (`permissions: {}` no topo; `contents: read` no job de auditoria/build/higiene e `contents: read` + `security-events: write` no job CodeQL).
- **Referência técnica:** GitHub Actions Security Hardening; OWASP Top 10 A06:2021 (Vulnerable and Outdated Components).
- **Risco residual:** Baixo (a execução efetiva ocorrerá após push/merge no GitHub; proteção de branch e Secret Scanning requerem ativação manual no painel do GitHub).
- **Situação atual:** **Implementada localmente (ativa após push ao repositório remoto)**.

---

### SEC-10 — Dependências não utilizadas e arquivos auxiliares no repositório
- **Tipo:** Recomendação preventiva / higiene de cadeia de suprimentos
- **Arquivo e linha:** `package.json` (linhas 12 e 16: `clsx`, `tailwind-merge`); diretório `desing system/`; `public/brand/ass-principal-{azul,rosa,roxo,vinho}.png`
- **Descrição técnica:** `clsx` e `tailwind-merge` não são importados em `src/` (o tree-shaking do Vite os remove do bundle final, mas permanecem em `node_modules`). A pasta `desing system/` contém protótipos HTML externos (não publicados em `dist/`). Quatro PNGs em `public/brand/` são copiados para `dist/brand/` sem referência no código.
- **Evidência encontrada:** Varredura completa em `src/` e `index.html`.
- **Impacto potencial:** Mínimo (ligeiro aumento da superfície de manutenção em `package-lock.json` e tamanho do deploy estático).
- **Probabilidade de exploração:** Muito baixa.
- **Classificação de severidade:** **INFORMATIVA**
- **Correção recomendada:** Avaliar com o mantenedor a remoção de `clsx` e `tailwind-merge` (com atualização controlada do `package-lock.json`), arquivamento da pasta `desing system/` fora do repositório (ou mantê-la apenas como referência local) e revisão dos 4 PNGs não referenciados. Também é recomendável avaliar a remoção dos parâmetros de rastreamento (`?mdxt=...&utm_source=qr`) da URL do Instagram em `src/data/siteContent.ts` caso não sejam necessários.
- **Referência técnica:** OWASP Software Supply Chain Security.
- **Risco residual:** Mínimo.
- **Situação atual:** **Documentada para decisão do responsável (não removida sem autorização para preservar ativos e lockfile)**.

---

### SEC-11 — Limitações de WAF e Rate Limiting gerenciados na hospedagem padrão (Netlify)
- **Tipo:** Recomendação preventiva de infraestrutura
- **Arquivo e linha:** Infraestrutura externa (painel Netlify / DNS)
- **Descrição técnica:** Embora a Netlify inclua mitigação DDoS (L3/L4/L7) em todos os planos e as regras de `netlify.toml` agora retornem HTTP `404` diretamente na borda para varreduras conhecidas, o WAF gerenciado da Netlify e regras avançadas de Rate Limiting dependem do plano Enterprise com High-Performance Edge.
- **Evidência encontrada:** Documentação oficial da Netlify sobre *Advanced Web Security* e contexto dos logs com sondas WordPress.
- **Impacto potencial:** Bots automatizados persistentes podem continuar enviando requisições que consomem cota de tráfego/banda (embora sem risco de exploração de WordPress/PHP, pois esses recursos não existem).
- **Probabilidade de exploração:** Alta para varreduras genéricas da internet; impacto real de segurança baixo.
- **Classificação de severidade:** **INFORMATIVA**
- **Correção recomendada:** Seguir o guia em `docs/security/SECURITY_DEPLOY.md` para habilitar HTTPS/domínio canônico na Netlify e, se o volume de tráfego automatizado vier a incomodar operacionalmente, avaliar o uso de proxy/WAF gratuito na camada DNS (ex.: Cloudflare Free) à frente do domínio.
- **Referência técnica:** Documentação oficial Netlify Security & DDoS Protection.
- **Risco residual:** Baixo.
- **Situação atual:** **Documentada (depende de ação/decisão operacional no painel de hospedagem/DNS)**.

---

## 5. Riscos Residuais e Limitações da Auditoria

### Riscos residuais
1. **Aplicação em produção pendente:** Os cabeçalhos HTTP e bloqueios de borda em `netlify.toml` só entram em vigor após deploy autorizado na Netlify.
2. **HSTS sem `includeSubDomains`/`preload`:** Mantido propositalmente conservador (`max-age=31536000`) até confirmação de que todos os subdomínios sob o domínio principal suportam HTTPS.
3. **Configurações remotas fora do repositório:** Proteção de branches, GitHub Secret Scanning, HTTPS/certificado TLS na Netlify, registros DNS (CAA/DNSSEC) e regras de Firewall/WAF não podem ser auditados ou alterados apenas via repositório local.
4. **Edição manual de mensagem no WhatsApp:** Por design (site estático sem backend), o pré-agendamento direciona para o WhatsApp do usuário, onde o texto pode ser alterado antes do envio. O consentimento formal (TCLE/LGPD) deve continuar sendo validado clinicamente no atendimento.

### Limitações da auditoria
- Não foram executados testes contra o ambiente de produção nem contra servidores de terceiros (WhatsApp, Instagram, CNPq Lattes, Netlify).
- Os testes de cabeçalhos HTTP, redirecionamentos/404 e CSP foram executados localmente em servidor emulador fiel às regras de `netlify.toml` acoplado ao Microsoft Edge headless; a validação final contra a borda real da Netlify deve ser executada imediatamente após o deploy (ver `SECURITY_DEPLOY.md`).
- Ferramentas externas de Lighthouse/DAST em produção não foram executadas por não haver autorização de publicação nesta etapa.
