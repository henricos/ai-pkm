# Guia de Setup Local — ai-pkm

Este documento descreve como subir a aplicação `ai-pkm` em ambiente local/dev a partir do zero. Este guia cobre apenas o fluxo de desenvolvimento com `npm run dev`.

---

## Pré-requisitos

- **Node.js** >= 20.9.0 (`node --version`)
- **npm** >= 10.x (incluído com Node.js 20)
- **Repositório `pkm`** disponível por path local (ex: `/home/user/pkm`)

---

## 1. Clone e instalação

```bash
git clone <url-do-repositorio> ai-pkm
cd ai-pkm
npm install
```

---

## 2. Configuração de desenvolvimento

A configuração de dev fica em `.env.development`, **versionado de propósito**: o `npm run dev`
o carrega sozinho e não há nada para copiar ou preencher. Ele só contém valores locais
descartáveis. Segredos reais nunca entram nele: exporte-os no seu shell e, se precisar,
referencie-os como `VAR=${VAR}`.

O único passo manual é ligar o repositório de conteúdo à raiz do projeto. Com o `pkm` clonado
ao lado do `ai-pkm`:

```bash
ln -s ../pkm pkm
```

### Variáveis

| Variável | Valor em dev | Observação |
|---|---|---|
| `AUTH_USERNAME` / `AUTH_PASSWORD` | `dev` / `dev-password` | Login local; a senha exige no mínimo 8 caracteres |
| `NEXTAUTH_SECRET` | valor descartável | Assina o cookie de sessão; no mínimo 32 caracteres |
| `APP_BASE_PATH` | `/pkm` | Prefixo de rota |
| `NEXTAUTH_URL` | `http://localhost:3000/pkm` | O pathname deve ser igual a `APP_BASE_PATH` |
| `PKM_PATH` | `${PWD}/pkm` | Caminho absoluto exigido; `PWD` é a raiz do projeto no `npm run dev` |
| `INDEX_PATH` | ausente | Em dev usa `./index`; em produção é obrigatória |

Para trocar um valor só na sua máquina, exporte a variável no shell: o ambiente prevalece sobre
o arquivo.

> **Produção** não usa este arquivo. As variáveis vêm do `compose.yaml`, com credenciais próprias.

---

## 3. Contrato de runtime paths

A aplicação resolve os paths de runtime por um contrato central:

- `PKM_PATH` aponta sempre para o repositório `pkm` montado externamente
- `INDEX_PATH` aponta para o diretório `index/` externo quando configurado
- `models/`, `reference/`, `.agents/skills/` e `AGENTS.md` continuam sendo artefatos
  versionados da aplicação e são resolvidos a partir da raiz do app

Em dev normal (`npm run dev` a partir da raiz do `ai-pkm`), `INDEX_PATH` pode ficar
ausente e a aplicação usa `./index` como fallback previsível.

Em produção, **`INDEX_PATH` é obrigatório**. O runtime falha cedo se essa variável
não for definida.

---

## 4. Executar em modo dev

```bash
npm run dev
```

O servidor sobe em `http://localhost:3000`.

> **Atenção:** O acesso correto é `http://localhost:3000/pkm` (com o prefixo).
> A raiz `http://localhost:3000/` retorna 404 — isso é comportamento esperado com
> `APP_BASE_PATH=/pkm`.

Este fluxo existe para desenvolvimento local. Para runtime empacotado via `docker compose`, use o `README.md`.

---

## 5. Verificação do fluxo

1. Abra `http://localhost:3000/pkm` no navegador
2. Sem sessão ativa, deve redirecionar automaticamente para `/pkm/login`
3. Na tela de login, entre com `dev` / `dev-password` (definidos no `.env.development`)
4. Após login bem-sucedido, você verá a home autenticada com a lista de tópicos do PKM

---

## 6. Aviso de segurança

Esta aplicação foi projetada para uso **local/dev single-user**:

- **Credenciais:** a comparação é por igualdade de string simples — adequada para
  uso local, **insuficiente para exposição pública**.
- **Exposição pública:** antes de expor esta aplicação na internet, adicione:
  - Rate limiting nas rotas de login (ex: `next-rate-limit`)
  - Hashing de senha com bcrypt ou similar
  - HTTPS com `secure=true` nos cookies (configurar `NEXTAUTH_URL` com `https://`)
- **`NEXTAUTH_SECRET`:** deve ter ≥ 32 caracteres aleatórios. Use `openssl rand -base64 32`.
  Nunca use valor previsível.
- **`.env.development`:** é público e versionado. Nunca escreva nele uma credencial real nem reutilize seus valores fora de dev.

---

## 7. Troubleshooting

### `NEXTAUTH_SECRET é obrigatório` ao subir

O `.env.development` só é carregado por `npm run dev`. Em `npm run build` e `npm start`, as
variáveis precisam vir do ambiente.

### Erro de sincronia: `APP_BASE_PATH=/pkm` mas `NEXTAUTH_URL` não termina em `/pkm`

A aplicação valida que o pathname de `NEXTAUTH_URL` coincide com `APP_BASE_PATH`.
Se você ver uma mensagem como `NEXTAUTH_URL deve terminar com APP_BASE_PATH`, corrija
o `.env.development` para garantir sincronia:

```env
# CORRETO — pathname de NEXTAUTH_URL deve terminar em /pkm
APP_BASE_PATH=/pkm
NEXTAUTH_URL=http://localhost:3000/pkm

# ERRADO — vai causar falha no startup
APP_BASE_PATH=/pkm
NEXTAUTH_URL=http://localhost:3000
```

### Erro ao listar tópicos: `ENOENT .../topicos.json`

Verifique primeiro qual contrato de path está em uso:

- se `INDEX_PATH` estiver definido, confirme que ele aponta para um diretório válido
- se `INDEX_PATH` estiver ausente em dev, confirme que `index/topicos.json` existe na
  raiz versionada do `ai-pkm`

Se os índices estiverem ausentes, rode a skill `/recriar-indices` para regenerá-los
a partir do repositório `pkm`.

### `PKM_PATH inválido` ou tópicos não aparecem

Verifique que o symlink `pkm` existe na raiz do projeto e aponta para o repositório `pkm`, e que
o `npm run dev` foi iniciado a partir da raiz.
Caminhos relativos como `pkm` ou `./pkm` podem funcionar em dev mas quebram em
outros contextos. Use sempre o path completo.

### `INDEX_PATH é obrigatório em produção`

Você subiu a aplicação com `NODE_ENV=production` sem informar o path externo dos
índices. Configure `INDEX_PATH` explicitamente antes de iniciar o runtime empacotado
e siga o fluxo de `docker compose` descrito no `README.md`.

### Cookie de sessão não persiste

Confirme que `NEXTAUTH_SECRET` tem pelo menos 32 caracteres. Chaves muito curtas
podem causar falhas silenciosas na assinatura do JWT.

---

*Última atualização: Phase 12 — Tests and Operational Documentation (v2.2)*
