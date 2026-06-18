# 🔐 Broken Access Control — OWASP Juice Shop

Análise prática de vulnerabilidades de **Broken Access Control** (OWASP Top 10 A01:2025) em ambiente controlado, utilizando a aplicação intencionalmente vulnerável [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/).

---

## 🧪 Ambiente

| Item | Detalhe |
|---|---|
| Aplicação | OWASP Juice Shop (bkimminich/juice-shop) |
| Execução | Docker (versão 28.4.0) |
| Acesso | http://localhost:3000 |
| Navegador | Google Chrome + DevTools |
| Sistema Operacional | Windows 11 |

---

## 📁 Estrutura

```
juice-shop-broken-access-control/
├── README.md
└── explorations/
    ├── 01-idor-horizontal-privilege-escalation.md
    ├── 02-missing-function-level-access-control.md
    ├── 03-forced-browsing.md
    └── 04-jwt-algorithm-none-attack.md
```

---

## 📋 Cenários

### 1. IDOR + Escalação Horizontal de Privilégios

**Vulnerabilidade:** A aplicação expõe referências diretas a objetos internos na URL — como IDs de pedidos — sem verificar se o usuário autenticado tem autorização para acessar aquele recurso específico.

**Técnica:** Substituição do identificador na URL com sessão de outro usuário.

**Impacto:** Exposição do resumo completo do pedido da vítima, incluindo itens, valor e endereço de entrega.

**Classificação:** MITRE CWE-639 | OWASP A01:2025

**Mitigação:**
- Verificar no servidor se o recurso pertence ao usuário autenticado
- Filtrar consultas com `user_id` autenticado como condição obrigatória: `SELECT * FROM orders WHERE user_id = :current_user AND id = :order_id`
- Tratar a sessão como fonte de autoridade — UUIDs reduzem enumeração, mas não substituem validação
- Monitorar requisições sequenciais a múltiplos identificadores

---

### 2. Controle de Acesso Ausente no Nível de Função

**Vulnerabilidade:** Endpoints restritos a administradores permanecem acessíveis a usuários comuns pela ausência de verificação de autorização no servidor. Ocultar elementos na interface não protege a rota.

**Técnica:** Requisição JavaScript direta ao endpoint `GET /api/Users/` com token de usuário comum.

**Impacto:** Listagem completa de 27 usuários cadastrados, incluindo e-mails, papéis e tokens de acesso.

**Classificação:** OWASP A01:2025 | OWASP API5:2023

**Mitigação:**
- RBAC com negação por padrão: acesso negado até prova de autorização; HTTP 403 para qualquer papel diferente do exigido
- Controladores administrativos herdam de um controlador abstrato com verificação de papel, sem exceções
- Rotas administrativas isoladas, com autenticação e autorização independentes
- Testes funcionais que validem explicitamente que usuários sem papel adequado recebem acesso negado

---

### 3. Navegação Forçada (Forced Browsing)

**Vulnerabilidade:** Rotas e recursos não vinculados à interface permanecem acessíveis por ausência de autorização no servidor. A segurança por obscuridade não é um mecanismo de proteção válido.

**Técnica:** Inserção manual de rotas restritas na barra de endereços do navegador, sem autenticação administrativa.

**Rotas testadas:**
- `/#/score-board` — painel interno de desafios
- `/#/web3-sandbox` — ambiente de contratos inteligentes
- `/ftp` — listagem pública de arquivos internos

**Impacto:** Acesso a painéis internos e listagem pública do diretório `/ftp` com arquivos confidenciais (backups, KeePass, configurações).

**Classificação:** MITRE CWE-548 | OWASP A01:2025

**Mitigação:**
- RBAC em todas as rotas sensíveis com verificação de papel no servidor
- Desativar a listagem de diretórios na configuração do servidor
- Manter arquivos confidenciais fora do diretório raiz, acessíveis apenas via endpoints autenticados
- Monitorar tentativas de acesso forçado e aplicar rate limiting

---

### 4. Escalação de Privilégios Vertical — JWT Algorithm None Attack

**Vulnerabilidade:** Quando a aplicação aceita tokens JWT com `alg: none`, a assinatura não é validada. O servidor delega ao cliente a definição do algoritmo de verificação, permitindo que o atacante modifique livremente o payload sem conhecer a chave secreta.

**Técnica:** Adulteração manual do token JWT via Console do navegador — cabeçalho alterado para `alg: none`, payload modificado para `role: admin`, token remontado sem assinatura e reinserido no `localStorage`.

**Impacto:** Acesso ao painel administrativo com total controle sobre funções administrativas, exposição de dados de 27 usuários cadastrados.

**Classificação:** MITRE CWE-347 + CWE-269 (alta severidade) | OWASP A01:2025

**Mitigação:**
- Rejeitar `alg: none` e aceitar apenas algoritmos seguros como RS256 ou ES256 — algoritmo definido pelo servidor, nunca pelo cliente
- Validação obrigatória da assinatura em toda requisição, sem exceção
- Atributos como `role` lidos apenas após validação da assinatura; tokens de curta duração com refresh tokens
- Segredo de assinatura com mínimo de 64 caracteres gerados por fonte segura
- Testes automatizados verificando comportamento com `alg: none`, tokens sem assinatura e payload adulterado

---

## 📊 Síntese dos Resultados

| Cenário | Vulnerabilidade | Técnica | Resposta | Impacto |
|---|---|---|---|---|
| 1 | IDOR + Escalação Horizontal | Substituição de ID na URL | HTTP 200 OK | Dados do pedido da vítima expostos |
| 2 | Controle de Acesso Ausente no Nível de Função | Requisição JS ao `GET /api/Users/` | HTTP 200 OK | 27 usuários expostos com e-mails e tokens |
| 3 | Navegação Forçada | Inserção manual de rotas restritas | HTTP 200 OK | Acesso a painéis internos e diretório `/ftp` |
| 4 | JWT Algorithm None Attack | Adulteração do token JWT | HTTP 200 OK | Acesso total ao painel administrativo |

Em todos os cenários, a aplicação retornou **HTTP 200 OK** — confirmando a ausência de verificações de autorização no servidor. Nenhum ataque exigiu ferramenta especializada ou conhecimento técnico avançado. Todos foram reproduzidos exclusivamente com o navegador.

---

## 📚 Referências

- [OWASP Top 10 A01:2025 — Broken Access Control](https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/)
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/)
- [MITRE CWE-639](https://cwe.mitre.org/data/definitions/639.html)
- [MITRE CWE-548](https://cwe.mitre.org/data/definitions/548.html)
- [MITRE CWE-347](https://cwe.mitre.org/data/definitions/347.html)
- [PortSwigger — Access Control](https://portswigger.net/web-security/access-control)
- [PortSwigger — JWT Attacks](https://portswigger.net/web-security/jwt)
- [NIST SP 800-53 Rev. 5.2.0](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)

---

## ⚠️ Aviso

Todos os testes foram realizados exclusivamente na aplicação **OWASP Juice Shop**, que é intencionalmente vulnerável e desenvolvida para fins educacionais. Nenhum sistema real foi testado ou comprometido.
