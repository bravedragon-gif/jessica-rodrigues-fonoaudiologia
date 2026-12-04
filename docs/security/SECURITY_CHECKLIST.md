# Checklist Contínuo de Segurança — Manutenção e Operação

Utilize este checklist operacional para manter o nível de segurança do site institucional ao longo do tempo.

---

## 1. Antes de Cada Deploy (Release Gate)

- [ ] Executar `npm run build` sem erros de TypeScript ou Vite.
- [ ] Executar `npm audit --audit-level=moderate` e revisar qualquer alerta novo.
- [ ] Confirmar que `dist/` **não** contém arquivos `.map`, `.env*`, `.git`, `.sql`, `.bak`, `.pem`, `.key` nem arquivos de protótipo (`desing system/`).
- [ ] Confirmar que nenhum segredo, token ou chave privada foi inserido em `src/`, `public/` ou `index.html`.
- [ ] Se novos recursos externos (fontes, scripts, iframes, imagens de CDN) foram adicionados:
  - [ ] Avaliar primeiro se podem ser hospedados localmente.
  - [ ] Quando inevitável, aplicar Subresource Integrity (`integrity` + `crossorigin`) em scripts/CSS estáticos de CDN.
  - [ ] Atualizar a política CSP em `netlify.toml` seguindo o princípio do menor privilégio e validar em Deploy Preview antes da produção.
- [ ] Verificar no console do navegador (DevTools) a ausência de erros JavaScript e violações de CSP em desktop e mobile.
- [ ] Validar links externos (`https://` + `rel="noopener noreferrer"`) e o fluxo completo do formulário de pré-agendamento (incluindo obrigatoriedade do TCLE na modalidade on-line).
- [ ] Confirmar que o workflow `.github/workflows/security.yml` (Auditoria + CodeQL) passou no Pull Request.

---

## 2. Auditoria Periódica de Dependências (Mensal / Dependabot)

- [ ] Revisar os Pull Requests abertos semanalmente pelo Dependabot (`.github/dependabot.yml`).
- [ ] Priorizar atualizações de correção de segurança (`patch`/`minor`) após validar `npm run build` e preview.
- [ ] Avaliar atualizações `major` (React, Vite, Tailwind, TypeScript) em branch isolada antes de mesclar.
- [ ] Revisar se há dependências não utilizadas em `package.json` (como `clsx` e `tailwind-merge` identificadas na auditoria inicial) e removê-las de forma controlada.
- [ ] Nunca executar `npm audit fix --force` às cegas sem revisão de breaking changes.

---

## 3. Monitoramento de Logs (Mensal ou Pós-Incidente)

- [ ] Acompanhar relatórios de tráfego/logs disponíveis na Netlify (ou no provedor DNS/CDN caso utilize Cloudflare).
- [ ] Confirmar que sondas automatizadas (`/wp-admin/*`, `/wp-login.php`, `/.env`, `/.git/*`, `/phpmyadmin/*`) continuam recebendo HTTP `404` (nunca `200`).
- [ ] Investigar picos anômalos de consumo de banda ou requisições repetitivas de um mesmo IP/ASN.
- [ ] Validar que `/robots.txt` continua retornando HTTP `200` com `text/plain`.

---

## 4. Revisão de Credenciais e Acessos (Trimestral)

- [ ] Confirmar autenticação multifator (MFA/2FA) ativa nas contas de:
  - [ ] GitHub (mantenedor do repositório).
  - [ ] Netlify (conta de publicação).
  - [ ] Registrador do domínio / provedor DNS.
- [ ] Revisar tokens de acesso pessoal (PAT), chaves SSH e apps conectados ao GitHub e à Netlify; revogar acessos não utilizados.
- [ ] Verificar se o **GitHub Secret Scanning** e **Push Protection** continuam habilitados nas configurações de segurança do repositório.

---

## 5. Segurança do Domínio, DNS e TLS (Semestral)

- [ ] Confirmar renovação automática do certificado TLS (Let's Encrypt na Netlify) e validade da cadeia.
- [ ] Confirmar redirecionamento consistente `http://` -> `https://` e domínio canônico (`www` -> apex ou apex -> `www`) sem loops.
- [ ] Verificar se o domínio principal possui registro **CAA** (Certificate Authority Authorization) limitando emissão de certificados às CAs autorizadas (ex.: `letsencrypt.org`).
- [ ] Verificar suporte a **DNSSEC** no registrador/provedor DNS.
- [ ] Caso o domínio utilize e-mail profissional (`@seudominio.com.br`), validar registros **SPF**, **DKIM** e **DMARC** contra spoofing/phishing em nome da profissional.
- [ ] Antes de evoluir HSTS para `includeSubDomains` e `preload`, auditar **todos** os subdomínios existentes para garantir 100% de cobertura HTTPS.

---

## 6. Revisão de Regras de Firewall e Borda (Semestral)

- [ ] Revisar as regras `[[redirects]]` em `netlify.toml` para garantir que nenhum caminho legítimo foi afetado e que novos padrões relevantes de varredura estejam cobertos.
- [ ] Revisar regras manuais de Firewall Traffic Rules / Rate Limiting no painel da Netlify (ou no Cloudflare, se adotado) garantindo que mecanismos de busca (Googlebot, Bingbot), monitores de uptime e usuários legítimos não sejam bloqueados.

---

## 7. Testes de Segurança Recorrentes (Semestral ou Após Mudanças Estruturais)

- [ ] Validar cabeçalhos HTTP em produção via `curl -sSI https://SEU_DOMINIO/` e ferramenta externa de inspeção passiva (ex.: SecurityHeaders.com / Mozilla Observatory).
- [ ] Validar configuração TLS via SSL Labs (verificação passiva de protocolo TLS 1.2/1.3 e cifras).
- [ ] Verificar indexação no Google Search Console (ausência de páginas 404 indexadas ou erros de rastreamento de `robots.txt`).
- [ ] Reexecutar checagem funcional de acessibilidade, desempenho e responsividade (Lighthouse no Chrome/Edge DevTools).
