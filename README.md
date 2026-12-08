# Estúdio de Novelinhas — versão portátil (v2)

Um app web **estático** (HTML, CSS e JavaScript puro, sem servidor e sem etapa de build) para criar novelinhas: premissas, roteiro, fichas de personagens, cenas e prompts prontos para colar no Google Flow. A **v2** adiciona os módulos de **geração visual** (retratos de referência, adereços e cenários vazios) e a **preparação para automação de vídeo** (fila de cenas + rota de API oficial, sem login/senha do Flow — entenda o porquê na seção "Automação de vídeo").

É um projeto do **Marcos**. Esta versão portátil roda igual em qualquer hospedagem estática gratuita — GitHub Pages, Vercel, Netlify ou Cloudflare Pages — e também direto do arquivo, no seu computador.

> **Importante:** nesta versão, os projetos ficam salvos no **navegador** (localStorage) do aparelho onde você usa. Se limpar os dados do navegador, os projetos somem — use o botão **Backup (JSON)** no topo do app para guardar uma cópia e **Restaurar backup** para recuperar. A geração de textos é feita por **modelos locais (templates)** embutidos no app, não por uma IA na nuvem.

## O que o app faz

- **Projetos**: criar, listar e apagar novelinhas (título, gênero, formato, tema/premissa).
- **Premissas**: gera 3 sugestões por gênero (Traição, Segredo de herança, Drama de família e outros) com score de viralização.
- **Roteiro (bíblia)**: fichas de personagens com descrição física padronizada em inglês — repetida palavra por palavra em todos os prompts, para manter o mesmo rosto/figurino —, cenários e roteiro resumido de 5 episódios com gancho.
- **Cenas e prompts — receita anti-erro**: 1 ação por clipe, no máximo 1 fala curta (~12 palavras), estado inicial explícito, trava negativa de continuidade ("neste clipe ele nunca...") e divisão automática de beats em clipes A/B. Prompt em inglês com falas em português e botão **Copiar prompt** por cena.
- **Lint/correção**: verifica as cenas e aponta/corrige fala dupla, fala longa demais, sequência de ações e contradição de adereço.
- **Geração visual (v2)**: na aba **Visuais**, cada personagem ganha um **prompt de retrato de referência** (com a âncora física completa) para travar o rosto; a história ganha uma lista de **adereços/objetos-chave** (documento, chave, envelope, teste de gravidez…), cada um com função na história e **prompt de foto do objeto isolado** (fundo neutro, sem pessoas, sem marcas); e cada cenário ganha um **prompt de cenário vazio** (establishing shot, sem personagens). Tudo com botão de copiar e estado **pendente/gerado** por item.
- **Capa & postagem**: gera título de postagem, descrição e 5 hashtags.
- **Custos**: estimativa por modelo do Google Flow (Lite 10, Fast 20, Quality 100 créditos por clipe), com modo teste (gerar só a cena 1 primeiro e aprovar antes do lote).
- **Automação (preparação, v2)**: na aba **Automação (API)**, o app monta a **fila de cenas** do projeto em ordem, com estimativa de custo por modelo de vídeo (Veo), para gerar no **modo manual assistido** (copiar prompt → gerar → marcar como gerado). A chamada automática via API oficial fica preparada para a etapa de publicação — ver a seção "Automação de vídeo" abaixo.
- **Exportar/Importar**: baixa o projeto completo em `.md` (agora incluindo retratos, adereços, cenários e a fila de automação) e importa um roteiro `.md` para criar um projeto.

## Geração visual (retratos, adereços e cenários)

Ordem de trabalho recomendada, na aba **Visuais** do projeto (depois de gerar a bíblia):

1. **Retratos de referência** — gere primeiro a foto de cada personagem com o prompt de retrato. É essa imagem que você reutiliza como referência no Google Flow para o personagem não mudar de rosto entre os clipes.
2. **Adereços** — gere a foto de cada objeto-chave **isolado** (fundo neutro, sem pessoas, sem marcas). Esses objetos são os que aparecem nos closes e nos ganchos: o documento da renúncia, a chave do celeiro, o envelope do testamento, o celular com o áudio…
3. **Cenários vazios** — gere a foto de cada cenário **sem personagens** (establishing shot). Serve de base visual para as cenas daquele lugar.

O app não gera as imagens por dentro (versão estática, sem servidor): ele prepara o prompt certo, com botão **Copiar**, e você marca cada item como **gerado** quando produzir a foto no Flow ou em outro gerador de imagens.

## Automação de vídeo: por que não tem login/senha do Flow

**Não** existe — e não vai existir nesta versão — um campo para colocar seu login e senha do Google Flow. Três motivos práticos:

1. **Segurança**: um site estático roda inteiro no navegador; não há cofre de verdade para guardar uma senha. Senha salva em página estática é senha exposta.
2. **O Google bloqueia**: login automatizado esbarra em verificação em duas etapas, captcha e checagens de dispositivo. Na prática, quebra toda hora.
3. **Risco para a conta**: insistir em login automatizado pode travar ou sinalizar a sua conta do Google — justamente a conta que tem os créditos do Flow.

### As duas rotas de automação que fazem sentido

**Rota A — Agente local (futuro), para usar os créditos do Flow**
Um programinha rodando **no seu computador**, com você logado no seu navegador, operando o Flow por você (colar prompt → gerar → baixar). É assim que a automação com a sua assinatura/créditos do Flow pode funcionar um dia, porque o login continua sendo o seu, no seu aparelho. Fica como fase futura deste projeto.

**Rota B — API oficial (Veo/Gemini), preparada nesta v2**
O Google oferece acesso oficial por API (chave criada no **Google AI Studio**). Atenção: **a cobrança da API é separada** da assinatura e dos créditos do Flow — paga-se por geração, direto na conta do Google AI Studio, conforme a tabela do Google. Nada de senha: é uma **chave de API**, feita para programas usarem.

O que a v2 já faz nessa rota:

- Aba **Automação (API)** com campo para a chave do Google AI Studio, salva **somente no localStorage do seu navegador** (separada dos projetos: ela **não** entra no Backup JSON nem no `.md` exportado).
- Seletor de modelo de vídeo (Veo 3.1 Quality/Fast/Lite) com **estimativa de custo** da fila.
- Botão **"Gerar fila de cenas"**: monta a fila ordenada de prompts do projeto. **Sem chave**, a fila roda no **modo manual assistido** (copiar → gerar no Flow → marcar como gerado). **Com chave**, o app apenas avisa que a chamada automática será habilitada na etapa de publicação — **nesta versão nenhuma chamada de API é feita**.

### O que muda na publicação para ligar a Rota B

Chave de API **nunca** deve ficar no código que vai para o GitHub nem ser chamada direto do navegador. O desenho certo, quando formos publicar:

```
Navegador (este app)  →  função serverless do projeto (Vercel Functions, ex.: /api/gerar-video)
                              │  lê a chave da variável de ambiente GEMINI_API_KEY
                              ▼
                         API oficial do Google (Veo/Gemini)
```

- A chave vai cadastrada como **variável de ambiente** nas configurações do projeto na Vercel (Environment Variables) — não no código, não no repositório.
- A função serverless recebe o prompt, chama a API oficial no servidor e devolve o resultado.
- No código do app, o ponto de integração já está marcado: procure por `TODO(automação-api)` e pela função `callVeoApiTODO` no `index.html`.

## Como rodar no seu computador

Jeito mais simples: **dê dois cliques no arquivo `index.html`** — ele abre no navegador e já funciona.

Se preferir rodar com um servidorzinho local (recomendado, evita qualquer bloqueio do navegador a arquivos locais):

```bash
# dentro da pasta do projeto, escolha UMA das opções:
python3 -m http.server 8000
# ou
npx serve .
```

Depois abra `http://localhost:8000` no navegador.

## Como publicar grátis no GitHub Pages

Você precisa de uma conta gratuita no GitHub (github.com).

1. No GitHub, clique em **New repository** (botão verde "New").
2. Dê um nome, por exemplo `estudio-novelinhas`, deixe **Public** e clique em **Create repository**.
3. Na página do repositório, clique em **uploading an existing file** e arraste os arquivos desta pasta (`index.html`, `README.md`, `vercel.json`, `.gitignore`).
4. Clique em **Commit changes**.
5. Vá em **Settings → Pages** (menu lateral).
6. Em "Build and deployment", escolha **Deploy from a branch**, selecione a branch `main` e a pasta `/ (root)`, e salve.
7. Aguarde 1–2 minutos. Seu site estará no ar em um endereço como:
   `https://SEU-USUARIO.github.io/estudio-novelinhas/`

Pronto: hospedagem e endereço gratuitos, para sempre, enquanto o repositório existir.

## Como publicar grátis na Vercel

Você precisa de uma conta gratuita na Vercel (vercel.com) — dá para entrar com a própria conta do GitHub.

**Jeito 1 — pelo site (sem instalar nada):**
1. Suba esta pasta para um repositório no GitHub (passos 1–4 acima).
2. Na Vercel, clique em **Add New → Project** e escolha o repositório `estudio-novelinhas`.
3. Não mude nada nas configurações (é um site estático; o arquivo `vercel.json` já vem pronto). Clique em **Deploy**.
4. Em ~1 minuto seu site estará em um endereço como `https://estudio-novelinhas.vercel.app`.

**Jeito 2 — arrastar a pasta:**
1. Na Vercel, use a opção de importar/deploy e arraste esta pasta quando ela pedir os arquivos do projeto.

Toda vez que você atualizar os arquivos no GitHub, a Vercel republica o site sozinha.

## Domínio: o que é grátis e o que é pago

- **Grátis**: o subdomínio da plataforma (`*.github.io`, `*.vercel.app`, `*.netlify.app`, `*.pages.dev`). Funciona perfeitamente e não custa nada.
- **Pago**: domínio próprio do tipo `meuestudio.com.br` — não existe de forma confiável de graça. Custa em média **R$ 40–60 por ano** (ex.: registro.br) e pode ser apontado para a Vercel/GitHub Pages depois, nas configurações de domínio da plataforma.

## Estrutura da pasta

```
estudio-novelinhas-portatil/
├── index.html    → o app inteiro (página + estilos + lógica)
├── README.md     → este guia
├── vercel.json   → configuração mínima para a Vercel
└── .gitignore    → arquivos que o Git deve ignorar
```

## Como evoluir o projeto

Tudo mora no `index.html`, organizado em blocos comentados:

- **Modelos locais**: o objeto `GENRES` (gêneros, premissas, papéis e cenários) e as listas de nomes/âncoras — adicione gêneros e templates novos ali.
- **Receita anti-erro**: a função `generateScenes` monta os clipes e `buildPrompt` monta o texto final do prompt.
- **Lint**: as funções `lintScene`, `fixScene` e `runLint` — adicione regras novas seguindo o mesmo padrão (detectar → corrigir → relatar).
- **Geração visual**: `buildPortraitPrompt` (retratos), `generateProps` + `PROP_SETS`/`PROP_KEYWORDS` (adereços por gênero e por palavras-chave da premissa) e `buildEmptyScenarioPrompt` (cenários vazios). A função `ensureVisuals` preenche esses campos em projetos criados na v1.
- **Automação**: `buildAutomationQueue` monta a fila, `automationEstimate` calcula o custo, e `callVeoApiTODO` é o ponto único (marcado com `TODO(automação-api)`) onde a chamada real entrará na etapa de publicação, via função serverless.
- **Interface**: as funções `render*` desenham cada aba (`renderVisuals` e `renderAutomation` são as da v2); as ações estão nos `addEventListener` no bloco final.

Ideias naturais para o futuro: o agente local da Rota A (automação no seu computador usando seus créditos do Flow), ligar a Rota B na publicação (Vercel Functions + variável de ambiente), editar cenas na tela, salvar fichas no banco de elenco para reaproveitar entre novelas e gerar a capa em imagem (canvas).
