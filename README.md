# Estúdio de Novelinhas

**Crie novelinhas com IA, do roteiro à capa.**

Um app web **estático** (HTML, CSS e JavaScript puro, sem servidor e sem etapa de build) para criar novelinhas: premissas, bíblia da história, cenas e prompts prontos para colar no Google Flow. O Estúdio trabalha com **IA de verdade**: o app chama a API do **Google AI Studio (Gemini)** direto do navegador, usando **a sua própria chave gratuita**, e gera premissas, bíblia, roteiro de cenas, correções e textos de postagem sob medida para a sua história — no seu endereço e sob o seu controle.

É um projeto do **Marcos**. O Estúdio roda igual em qualquer hospedagem estática gratuita — GitHub Pages, Vercel, Netlify ou Cloudflare Pages — e também direto do arquivo, no seu computador.

> **Como a IA funciona aqui:** não há servidor. O navegador chama a API do Gemini usando a chave que **você** cola nas **Configurações da IA** do app. A chave fica salva **somente no localStorage do seu navegador**, numa chave separada (`en_gemini_key`): ela **não** está no código, **não** vai para o repositório e **não** entra no `.md` exportado. Sem chave, o app continua funcionando com os **modelos locais (templates)** como reserva — mas a geração completa é com a IA conectada.

> **Seus projetos** ficam salvos no **navegador** (localStorage) do aparelho onde você usa. Se limpar os dados do navegador, os projetos somem — exporte cada projeto em **.md** (aba **Entrega & Custos**) para guardar uma cópia do conteúdo. Projetos criados em versões anteriores continuam abrindo normalmente, e a sua chave de IA salva é preservada.

## Como conectar a sua chave gratuita do Google AI Studio

Leva uns 2 minutos, uma única vez por navegador:

1. Abra **aistudio.google.com/apikey** e entre com a sua conta do Google.
2. Clique em **"Create API key"** (Criar chave de API). O Google gera a chave na hora, de graça.
3. Copie a chave.
4. No Estúdio, clique em **Configurações da IA** (no topo da página).
5. Cole a chave no campo, escolha o modelo (**gemini-2.5-flash** é o padrão, rápido; **gemini-2.5-pro** é mais lento e capricha mais) e clique em **Salvar**.
6. Clique em **Testar conexão**. Se aparecer "Conexão OK", está tudo pronto: os botões de gerar passam a usar a IA.

Na tela de configurações, o passo a passo fica **recolhido**: é só tocar em **Mostrar como conectar** quando quiser rever as instruções (e em **Ocultar instruções** para fechar). O campo da chave, o **Salvar** e o **Testar conexão** ficam sempre visíveis.

Pronto. Daí em diante, **Gerar 3 premissas**, **Gerar fichas, cenários e roteiro**, **Gerar cenas do episódio**, **Corrigir problemas com IA** e **Gerar título, descrição e hashtags** usam a IA com a sua chave.

### Limites do plano gratuito

- O plano gratuito do Google AI Studio tem **limites de uso por minuto e por dia** (variam por modelo; o Flash costuma ser generoso). Se o app mostrar um aviso de **limite atingido (erro 429)**, não é defeito: aguarde um ou dois minutos e tente de novo — a cota renova sozinha.
- A cota é **da sua conta** no AI Studio e é separada dos créditos do Google Flow. Gerar textos aqui **não gasta créditos do Flow**.
- Erros comuns têm mensagem clara no app: chave inválida (confira se copiou a chave inteira), modelo não encontrado (troque o modelo nas configurações) e falha de rede (verifique a internet).
- Cuide da sua chave como cuida de uma senha: ela fica só no seu navegador, mas qualquer pessoa com acesso a esse navegador consegue vê-la nas configurações. Se desconfiar de vazamento, apague a chave no AI Studio e crie outra.

## O que o app faz

- **Visual moderno**: tema escuro elegante com destaque em gradiente violeta/rosa, cards arredondados, abas em formato de pílula e layout responsivo — fica com cara de aplicativo no celular e no computador.
- **Projetos**: criar, listar e apagar novelinhas (título, gênero, formato, tema/premissa). Importa um roteiro `.md` como novo projeto.
- **Premissas com IA**: gera 3 sugestões a partir do gênero e do seu tema/ideia, cada uma com título, gancho do episódio 1 e **score de viralização (0–100) com a justificativa em 1 linha**. Sem chave, usa os modelos locais por gênero (Traição, Segredo de herança, Drama de família e outros).
- **Bíblia com IA**: personagens (nome, papel, idade, personalidade, voz e **descrição física fixa em inglês — a âncora, repetida palavra por palavra em todos os prompts**, com figurino), cenários, adereços com função na história e a estrutura de **5 episódios** com título, resumo e gancho de cada um.
- **Cenas e prompts — receita anti-erro**: as cenas geradas com IA seguem a receita que evita os erros clássicos de geração de vídeo: **1 ação por clipe**, **no máximo 1 fala curta (~12 palavras)**, **estado inicial explícito**, **trava negativa de continuidade** ("neste clipe ele nunca...") e **divisão automática em clipes A/B** quando um momento tem 2 ações ou 2 falas. Cada cena traz **prompt de foto** (primeiro frame), **prompt de vídeo** para o Google Flow/Veo, fala, personagens e cenário, com botão **Copiar** em tudo.
- **Lint/correção**: o lint local verifica as cenas e aponta/corrige fala dupla, fala longa demais, sequência de ações e contradição de adereço. O botão **Corrigir problemas com IA** reescreve o prompt de cada cena com problema usando a IA, mantendo história, personagens e formato.
- **Geração visual**: na aba **Visuais**, cada personagem tem um **prompt de retrato de referência** (com a âncora completa) para travar o rosto; cada adereço tem **prompt de foto do objeto isolado** (fundo neutro, sem pessoas, sem marcas); cada cenário tem um **prompt de cenário vazio** (sem personagens). Tudo com estado **pendente/gerado** por item.
- **Capa & postagem**: título chamativo, descrição e **5 hashtags** gerados com IA, mais **prompts de capa em 9:16, 16:9 e 1:1**.
- **Custos**: estimativa por modelo do Google Flow (Lite 10, Fast 20, Quality 100 créditos por clipe), com modo teste (gerar só a cena 1 primeiro e aprovar antes do lote).
- **Automação (fila de cenas)**: a aba **Automação (API)** monta a **fila de cenas** do projeto em ordem, com estimativa de custo por modelo de vídeo, para o **modo manual assistido** (copiar prompt → gerar no Flow → marcar como gerado).
- **Exportar/Importar**: baixa o projeto completo em `.md` (premissas, fichas, retratos, adereços, cenários, cenas com prompts de foto e vídeo, capas, postagem e a fila) e importa um roteiro `.md` para criar um projeto.

## Geração visual (retratos, adereços e cenários)

Ordem de trabalho recomendada, na aba **Visuais** do projeto (depois de gerar a bíblia):

1. **Retratos de referência** — gere primeiro a foto de cada personagem com o prompt de retrato. É essa imagem que você reutiliza como referência no Google Flow para o personagem não mudar de rosto entre os clipes.
2. **Adereços** — gere a foto de cada objeto-chave **isolado** (fundo neutro, sem pessoas, sem marcas). Esses objetos são os que aparecem nos closes e nos ganchos: o documento da renúncia, a chave do celeiro, o envelope do testamento, o celular com o áudio…
3. **Cenários vazios** — gere a foto de cada cenário **sem personagens** (establishing shot). Serve de base visual para as cenas daquele lugar.

O app não gera as imagens por dentro (é um app estático, sem servidor): ele prepara o prompt certo, com botão **Copiar**, e você marca cada item como **gerado** quando produzir a foto no Flow ou em outro gerador de imagens.

## Automação de vídeo: por que não tem login/senha do Flow

**Não** existe — e não vai existir nesta versão — um campo para colocar seu login e senha do Google Flow. Três motivos práticos:

1. **Segurança**: um site estático roda inteiro no navegador; não há cofre de verdade para guardar uma senha. Senha salva em página estática é senha exposta.
2. **O Google bloqueia**: login automatizado esbarra em verificação em duas etapas, captcha e checagens de dispositivo. Na prática, quebra toda hora.
3. **Risco para a conta**: insistir em login automatizado pode travar ou sinalizar a sua conta do Google — justamente a conta que tem os créditos do Flow.

Repare que a **chave de API do AI Studio é diferente de senha**: ela foi feita para programas usarem, pode ser apagada e recriada a qualquer momento no AI Studio, e é ela que o Estúdio usa — só para gerar **textos**. A geração de **vídeo** continua manual assistida pela fila de cenas (ou, no futuro, por um agente local rodando no seu computador, com você logado no seu navegador).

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

Pronto: hospedagem e endereço gratuitos, para sempre, enquanto o repositório existir. **Para atualizar o site, basta substituir os arquivos no repositório pelos desta pasta** — os projetos salvos no navegador de quem usa o site não são afetados.

## Como publicar grátis na Vercel

Você precisa de uma conta gratuita na Vercel (vercel.com) — dá para entrar com a própria conta do GitHub.

**Jeito 1 — pelo site (sem instalar nada):**
1. Suba esta pasta para um repositório no GitHub (passos 1–4 acima).
2. Na Vercel, clique em **Add New → Project** e escolha o repositório `estudio-novelinhas`.
3. Não mude nada nas configurações (é um site estático; o arquivo `vercel.json` já vem pronto). Clique em **Deploy**.
4. Em ~1 minuto seu site estará em um endereço como `https://estudio-novelinhas.vercel.app`.

**Jeito 2 — arrastar a pasta:**
1. Na Vercel, use a opção de importar/deploy e arraste esta pasta quando ela pedir os arquivos do projeto.

Toda vez que você atualizar os arquivos no GitHub, a Vercel republica o site sozinha — inclusive esta atualização.

## Domínio: o que é grátis e o que é pago

- **Grátis**: o subdomínio da plataforma (`*.github.io`, `*.vercel.app`, `*.netlify.app`, `*.pages.dev`). Funciona perfeitamente e não custa nada.
- **Pago**: domínio próprio do tipo `meuestudio.com.br` — não existe de forma confiável de graça. Custa em média **R$ 40–60 por ano** (ex.: registro.br) e pode ser apontado para a Vercel/GitHub Pages depois, nas configurações de domínio da plataforma.

## Estrutura da pasta

```
index.html    → o app inteiro (página + estilos + lógica)
README.md     → este guia
vercel.json   → configuração mínima para a Vercel
.gitignore    → arquivos que o Git deve ignorar
```

## Como evoluir o projeto

Tudo mora no `index.html`, organizado em blocos comentados:

- **Cliente de IA**: `geminiGenerate` (a chamada à API do Gemini com a chave do usuário), `geminiJson`/`extractJson` (respostas em JSON com parsing defensivo) e os geradores `aiGeneratePremises`, `aiGenerateBible`, `aiGenerateScenes`, `aiFixScenePrompt` e `aiGenerateCaption`. Eles devolvem os **mesmos formatos de dados** usados pelo restante do app, então telas, lint e exportação não mudam. A chave e o modelo ficam em `getApiKey`/`getGeminiModel` (localStorage, chaves `en_gemini_key` e `en_gemini_model`).
- **Modelos locais (reserva)**: o objeto `GENRES` (gêneros, premissas, papéis e cenários) e as listas de nomes/âncoras — usados quando não há chave ou quando a IA falha.
- **Receita anti-erro**: `buildPrompt` (templates) e `buildScenePrompt` (cenas da IA) montam o prompt final no mesmo formato; `generateScenes` é a versão por templates.
- **Lint**: as funções `lintScene`, `fixScene` e `runLint` (regras locais) e o botão **Corrigir problemas com IA** (reescrita pela IA).
- **Geração visual**: `buildPortraitPrompt` (retratos), `generateProps` + `PROP_SETS`/`PROP_KEYWORDS` (adereços da reserva local) e `buildEmptyScenarioPrompt` (cenários vazios). A função `ensureVisuals` preenche esses campos em projetos criados em versões anteriores.
- **Automação**: `buildAutomationQueue` monta a fila, `automationEstimate` calcula o custo, e `callVeoApiTODO` marca o ponto onde a geração de vídeo via API entraria no futuro.
- **Interface**: as funções `render*` desenham cada aba; `renderAIStatus` cuida do selo "IA conectada" e do aviso de chave; as ações estão nos `addEventListener`.

Ideias naturais para o futuro: o agente local (automação no seu computador usando seus créditos do Flow), geração de vídeo via API oficial (Veo, com cobrança separada por geração), editar cenas na tela, salvar fichas no banco de elenco para reaproveitar entre novelas e gerar a capa em imagem (canvas).
