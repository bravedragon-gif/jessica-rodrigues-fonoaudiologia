# Guia de Deploy Seguro e Configurações de Hospedagem — Netlify

A plataforma de hospedagem identificada neste repositório é a **Netlify** (evidenciada por `netlify.toml` com `command = "npm run build"` e `publish = "dist"`).

Este guia detalha as configurações manuais recomendadas no painel da Netlify e no GitHub que **não podem ser aplicadas apenas por arquivos locais**, diferenciando com precisão o que está incluído gratuitamente do que depende de planos pagos conforme a documentação oficial da Netlify.

> **Importante:** Nenhuma alteração remota, mudança de DNS ou deploy em produção foi executado automaticamente nesta auditoria.

---

## 1. Disponibilidade de Recursos de Segurança na Netlify (Documentação Oficial)

> *Nota: Não assumimos valores comerciais fixos porque planos e limites podem variar ao longo do tempo; confirme os limites vigentes diretamente na documentação oficial da Netlify antes de qualquer contratação.*

| Recurso de Segurança | Plano Gratuito (Free / Starter) | Plano Pro | Plano Enterprise |
|---|---|---|---|
| **HTTPS / TLS automático (Let's Encrypt)** e **Force HTTPS** | Incluído | Incluído | Incluído |
| **Cabeçalhos HTTP customizados (`netlify.toml` `[[headers]]`)** | Incluído | Incluído | Incluído |
| **Redirecionamentos e bloqueios 404 na borda (`[[redirects]]`)** | Incluído | Incluído | Incluído |
| **Mitigação padrão contra DDoS (Camadas 3, 4 e 7)** | Incluído | Incluído | Incluído |
| **Firewall Traffic Rules (regras customizadas por IP/geo)** | Restrito (limite reduzido de regras por ruleset) | Limite expandido | Completo (até 500 regras/ruleset, políticas por equipe; requer High-Performance Edge) |
| **Rate Limiting (limitação de taxa)** | Restrito / básico conforme cota do plano | Capacidades intermediárias | Completo (requer High-Performance Edge) |
| **Web Application Firewall (WAF) gerenciado pela Netlify** | **Não incluído** | **Não incluído** | **Incluído** (requer High-Performance Edge) |

### Alternativa gratuita caso WAF / Rate Limiting avançados sejam desejados
Para um site institucional estático sem backend, o risco real de varreduras WordPress é nulo após os bloqueios HTTP `404` já configurados em `netlify.toml`. Contudo, se no futuro houver necessidade de filtrar grande volume de bots ou aplicar WAF/Rate Limiting sem contratar o plano Enterprise da Netlify, uma alternativa amplamente adotada é posicionar o DNS do domínio atrás da **Cloudflare (plano Free)** — avaliando antes os impactos de proxy/SSL (modo *Full (Strict)*) e a compatibilidade com a renovação do certificado na Netlify. Não é obrigatório no cenário atual.

---

## 2. Configurações Manuais Necessárias no Painel da Netlify

### 2.1. HTTPS, Certificado TLS e Domínio Canônico
1. Acesse **Site configuration → Domain management → Domains**.
2. Defina explicitamente um **Primary domain** (domínio canônico, ex.: `seudominio.com.br` ou `www.seudominio.com.br`). A Netlify redireciona automaticamente o alias secundário com HTTP `301` sem criar loops.
3. Em **HTTPS**, confirme que o certificado **Let's Encrypt** está provisionado e ativo.
4. Habilite **Force HTTPS** (redirecionamento automático `http://` → `https://`).
5. Em **Deploy previews / Branch deploys**, verifique se deploys de teste não estão sendo indexados indevidamente (a Netlify já envia `X-Robots-Tag: noindex` em URLs `.netlify.app` de preview por padrão, mas convém conferir).

### 2.2. Evolução futura de HSTS (`includeSubDomains` e `preload`)
Atualmente `netlify.toml` configura:
```toml
Strict-Transport-Security = "max-age=31536000"
```
**Não** adicione `includeSubDomains` nem `preload` antes de confirmar que:
- **Todos** os subdomínios atuais e futuros sob o domínio raiz (ex.: `www.`, `mail.`, `agenda.`, etc.) possuem HTTPS válido.
- O domínio principal não depende de nenhum serviço HTTP legado.

Somente após essa verificação, você poderá atualizar o valor em `netlify.toml` para `max-age=31536000; includeSubDomains; preload` e submeter o domínio em `hstspreload.org`, se desejado.

### 2.3. Configuração de Firewall / Proteção contra Bots e Rate Limiting na Netlify
1. Acesse **Site configuration → Access & security** (ou **Firewall Traffic Rules / Rate Limiting**, conforme o plano contratado).
2. **Não** bloqueie países inteiros nem ative CAPTCHA generalizado sem incidente real comprovado — isso prejudica pacientes, acessibilidade e SEO.
3. **Não** bloqueie User-Agents de mecanismos de busca legítimos (`Googlebot`, `Bingbot`) nem métodos `GET` e `HEAD`.
4. Caso identifique em logs um IP específico gerando abuso recorrente (flood), adicione uma regra pontual de bloqueio ou rate limit apenas para o padrão ofensivo.
5. Para planos Enterprise com High-Performance Edge, habilite o **Netlify WAF** inicialmente em modo de observação/log antes de ativar bloqueio estrito, validando que o formulário e os ativos estáticos não sofrem falsos positivos.

### 2.4. Configuração de Build na Netlify
Confirme em **Site configuration → Build & deploy → Continuous deployment**:
- **Build command:** `npm run build`
- **Publish directory:** `dist`
- **Production branch:** `main`
- **Environment variables:** confirmar que não existem variáveis sensíveis desnecessárias configuradas para este site estático.

---

## 3. Configurações Manuais Recomendadas no GitHub

1. **Branch Protection (`Settings → Branches` → `main`):**
   - Exigir Pull Request antes de fazer merge em `main`.
   - Exigir aprovação dos status checks do workflow `Security Audit & Build Verification` (`Dependency Audit & Publish Hygiene` e `CodeQL Static Analysis`).
   - Bloquear force-push e deleção da branch `main`.
2. **Code Security (`Settings → Code security`):**
   - Habilitar **Dependabot alerts** e **Dependabot security updates** (complementa `.github/dependabot.yml`).
   - Habilitar **Secret scanning** e **Push protection** (disponíveis gratuitamente em repositórios públicos no GitHub).
3. **Permissões padrão de Actions (`Settings → Actions → General`):**
   - Em *Workflow permissions*, selecionar **Read repository contents and packages permissions** (menor privilégio por padrão).

---

## 4. Procedimentos de Validação Após a Publicação em Produção

Assim que o merge em `main` e o deploy na Netlify forem autorizados e concluídos, execute as verificações abaixo substituindo `SEU_DOMINIO`:

### 4.1. Verificação de cabeçalhos HTTP e HTTPS
```bash
curl -sSI https://SEU_DOMINIO/
```
Confirmar na resposta:
- `HTTP/2 200`
- `content-security-policy:` contendo `default-src 'self'` e sem `unsafe-inline`/`unsafe-eval`
- `strict-transport-security: max-age=31536000`
- `x-content-type-options: nosniff`
- `x-frame-options: DENY`
- `referrer-policy: strict-origin-when-cross-origin`
- `permissions-policy:` presente
- `cross-origin-opener-policy: same-origin`
- `cross-origin-resource-policy: same-origin`
- Ausência de `x-xss-protection`

### 4.2. Verificação de redirecionamento HTTP → HTTPS e domínio canônico
```bash
curl -sSI http://SEU_DOMINIO/
```
Confirmar redirecionamento `301` para `https://SEU_DOMINIO/` sem cadeia excessiva nem loop.

### 4.3. Verificação de `robots.txt` e bloqueio de caminhos de varredura
```bash
curl -sSI https://SEU_DOMINIO/robots.txt
curl -sSI "https://SEU_DOMINIO/wp-admin/install.php?step=1"
curl -sSI https://SEU_DOMINIO/wp-login.php
curl -sSI https://SEU_DOMINIO/.env
curl -sSI https://SEU_DOMINIO/.git/config
curl -sSI https://SEU_DOMINIO/rota-inexistente-teste
```
Resultados esperados:
- `/robots.txt`: `HTTP/2 200` com `content-type: text/plain`
- Todos os demais caminhos: `HTTP/2 404` com `x-robots-tag: noindex, nofollow` e `cache-control: no-store`

### 4.4. Validação visual e funcional em navegador real
1. Abrir `https://SEU_DOMINIO/` em janela anônima (desktop e mobile).
2. Abrir DevTools → aba **Console** e aba **Network** e navegar por toda a página (Hero, Sobre Mim, Atendimentos, Artigos, Contato, Rodapé).
3. Confirmar **0 erros no console**, **0 violações de CSP** e **0 falhas de carregamento** de imagens/fontes.
4. Abrir os modais **TCLE On-line** e **Política de Privacidade (LGPD)**, expandir um artigo e testar o link do Lattes (`https://`).
5. Testar o formulário de pré-agendamento (confirmar que modalidade *On-line* exige aceite do TCLE e que o envio abre o WhatsApp corretamente).
6. Acessar `https://SEU_DOMINIO/pagina-inexistente` e confirmar exibição da página institucional `404` e funcionamento do botão de retorno à página inicial.
