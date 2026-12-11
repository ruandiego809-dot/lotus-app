# Lótus AI

**[English](#english) · [Português](#português)**

An agentic AI app for Android, built with Flutter/Dart: real-time chat, a real
Linux terminal inside the phone (PRoot, no root required), an integrated
browser the AI can drive, MCP servers, plugins, custom agents, skills, and
many AI providers — with no simulated results. Everything the app shows comes
from a real provider, a real command, or a real configuration.

Um app Android agentic de IA, feito em Flutter/Dart: chat em tempo real, um
terminal Linux real dentro do celular (PRoot, sem exigir root), um navegador
integrado que a IA controla, servidores MCP, plugins, agentes personalizados,
skills e vários provedores de IA — sem resultados simulados. Tudo que o app
mostra vem de um provedor real, de um comando real ou de uma configuração real.

> **About this repository:** this is the public page of the app —
> presentation and downloads (Releases). The Lótus AI source code is
> private and is not published here.
>
> **Sobre este repositório:** esta é a página pública do app —
> apresentação e downloads (Releases). O código-fonte do Lótus AI é
> privado e não é publicado aqui.

---

## English

### What Lótus is

Lótus AI is an Android application (Android 12+) that brings an autonomous AI
agent to your phone. The agent chats with streaming responses, runs real
commands in a real Linux environment on the device, creates and edits files,
drives an integrated browser, calls MCP servers and plugins, and asks for your
confirmation before anything sensitive. The interface is in Portuguese
(pt-BR).

The app never fakes results: responses come from providers you configure,
commands run in environments you authorize, model diagnostics reflect real
checks, and unavailable capabilities are reported as unavailable instead of
being simulated.

### Features

#### Chat

- Real-time streaming responses, with cancel, regenerate, edit, copy and share.
- Conversation history with search, pin, rename and delete; grouped in the
  side drawer (pinned / today / yesterday / last 7 days / older).
- Export a conversation as Markdown; message actions on demand; auto-scroll
  that only follows when you are already near the end, with a "go to end"
  button.
- Attachments through the **+** sheet: camera, photos, videos and files.
- Voice transcription and document reading (including PDF text extraction).
- A minimalist, collapsible chip shows tool/MCP activity; details expand on
  tap instead of occupying permanent bars.
- Context-usage indicator based on real token data when the provider reports
  it.

#### AI providers

- **OpenAI Compatible** and **Anthropic Compatible** endpoints, plus built-in
  support for Groq, OpenAI, Gemini, Anthropic, DeepSeek, Mistral, OpenRouter,
  NanoGPT, Kilo Gateway, OpenCode, Litepod and custom providers.
- Add, edit and remove providers with API key, base URL and headers; import and
  export provider configurations (API keys are never exported).
- Real model diagnostics: ✅ working, ❌ failing, ⏳ checking — based on actual
  lightweight probes, never simulated.
- A **"Get token/key"** button takes you straight to the provider's official
  developer site.
- Interactive browser sign-in where the provider officially supports it:
  Kilo Gateway uses the official device flow (the same mechanism as
  `kilo auth login`, with DPoP proof — no invented endpoints), and OpenRouter
  and NanoGPT sign in via PKCE. Providers that only offer API keys to third
  parties stay manual-key, and the app says so honestly.

#### Terminal and Linux on the phone (LótusCode + PRoot)

- A real PRoot environment on Android — **not** device root, and no rooting
  required. It runs inside Android's security boundaries.
- Alpine Linux is the initial distribution; you can install or import other
  PRoot distributions (including local rootfs images), rename, export, verify
  integrity/space, choose the storage folder, set per-distribution environment
  variables, and switch distributions without losing files.
- A live terminal inside the chat (expandable/collapsible) shows the command,
  environment, working directory, real-time output, errors and final result.
- The agent can run real commands, inspect output and errors, install
  dependencies, run scripts/tests, and create, edit, move and delete files.
- Dangerous-command protection: potentially destructive or privileged
  operations require explicit confirmation, and the hardest destructive
  commands are blocked by policy before they ever run.
- Remote environments too: SSH and a WebSocket bridge (`lotus-bridge`).

#### Integrated browser

- A browser inside the app that the AI can drive: navigate, read page text,
  click, fill forms and submit — with confirmation for actions, and the agent
  never fills password fields.
- Live browser card in the chat with URL, title, state and action history.

#### MCP, plugins, agents, skills and mentions

- **MCP (Model Context Protocol)**: local and remote servers, connect /
  disconnect, authentication, tools, resources and prompts, restart and
  removal — respecting Android's limits (see Limitations).
- **Plugins** with real registered tools, enable/disable, configuration and
  permission checks — not just a list of links.
- **Custom agents** with their own instructions, provider/model, associated
  tools and MCP servers, permissions and execution history.
- **`@` mentions** resolve to real agents, tools, plugins, MCP servers and
  integrations, with autocomplete and honest "unavailable" answers.
- **`/` skills system**: type `/` to pick a skill; a skill can activate
  several MCP servers and several agents at the same time.

#### Store (Loja) and connectors

- An integrated store for skills, plugins, MCP servers and agents, with online
  search against the official MCP Registry integrated into the search bar and
  a real, persistent "Installed" state (no duplicate installs).
- App connectors screen (Google, Microsoft 365, Notion and others) with honest
  configuration states — nothing is shown as connected unless it really is.
  GitHub, Kilo Gateway and Qoder Cloud Agents are native integrations.
- GitHub integration: profile, repositories, issues, branches, commits and
  file browsing, plus agent tools for reading files and creating issues (with
  confirmation).
- Qoder Cloud Agents via Personal Access Token, validated against the official
  Qoder API.

#### Shizuku

- Integration with [Shizuku](https://shizuku.rikka.app/) for ADB-level
  permission without root (Shizuku itself must be installed and activated on
  the phone; Lótus uses the permission when available).
- Elevated agent commands are opt-in (off by default), require per-command
  confirmation in the chat, and a policy blocks destructive commands even if
  approved.

#### Android integration

- A **Permissions** screen showing each permission's purpose and current
  state; permissions are requested only when you open the corresponding
  feature, never all at first launch.
- Camera, photo/video/file pickers (official Android pickers — no unrestricted
  storage access), notifications for long tasks, scheduled tasks,
  user-controlled memory (view/edit/delete, on-device), backup/restore,
  biometric/PIN app lock, home-screen widget, share-to-Lótus, and an in-app
  update check that can download the new APK directly.
- **Yolo mode** (automatic approval) is opt-in and off by default, with a
  danger warning; interface deletions and exit confirmation still ask.
- **Keep in background** (foreground service) is opt-in and off by default, so
  long tasks are less likely to be lost — with honest Android limits.
- Confirm-before-exit, so the back button doesn't throw you out of the app by
  accident.

#### Interface

- Its own design system, light and dark themes, a dark violet palette with
  gold only in details, a drawer with conversation history plus Explore
  destinations, and smooth animations. Usability inspired by modern agentic
  apps, with Lótus's own visual identity — no copied branding or assets.

### How it works

- **Flutter + Dart** is the app's base, with a Lótus design system and reusable
  components. Kotlin is used for deep Android integration through platform
  channels where needed.
- **Providers** are isolated from the UI: streaming adapters for OpenAI
  Compatible, Anthropic Compatible and Gemini protocols, plus the Kilo Gateway
  device flow.
- **PRoot** runs a real Linux userland (Alpine by default) inside the app's
  private storage; the agent, terminal and chat communicate through an
  event-streaming layer, so terminal output appears live in the chat.
- **MCP** servers, plugins, agents and skills share a central capability
  registry used by chat, `@` mentions and `/` skills alike.
- API keys and tokens live in the device's secure storage, never in the app
  database and never in logs.

### Requirements and installation

- **Android 12 or newer**, arm64 device.
- Lótus is distributed as an APK outside the Play Store (sideload): download
  the APK from this repository's
  [Releases](https://github.com/ruandiego809-dot/lotus-app/releases) and install
  it, allowing installation from your browser/file manager when Android asks.
- The app's `targetSdk` is intentionally 28: since Android 10, the system
  blocks `execve()` of files inside the app's private directory when
  `targetSdk > 28` (W^X), and PRoot needs to execute the rootfs binaries that
  live there. The app still runs on Android 12+ via sideload in compatibility
  mode, but this makes Play Store publication unviable — hence the APK
  distribution.
- You need at least one AI provider configured (API key or interactive
  sign-in) to chat. The Linux environment downloads on first use, after your
  confirmation.

### Security and honest limitations

- Keys and tokens stay in secure storage; secrets are never sent to the model,
  or logged.
- No simulated responses and no invented endpoints: diagnostics and
  authentication flows reflect how providers really work.
- Destructive actions require explicit confirmation (unless you deliberately
  turn on Yolo mode, which is off by default and still doesn't bypass Shizuku
  per-command confirmation or interface deletions).
- **PRoot is not root.** It cannot do what real root does; it runs a Linux
  userland within Android's app sandbox.
- **`targetSdk 28`** (required for PRoot) means no Play Store distribution;
  installation is by sideloaded APK.
- **MCP over stdio does not run on Android** (there is no `npx`/`node` on the
  phone): stdio servers appear in search results with the concrete reason
  they can't be installed, plus options to open the project or copy the
  configuration for a computer. Streamable HTTP MCP servers install normally.
- Some connectors (Google, Microsoft 365, Notion, Slack, Canva, Figma,
  Atlassian, HubSpot) need OAuth credentials that only the app owner can
  create; the app shows their real configuration state instead of pretending
  they are connected.
- PRoot and libtalloc are copyleft components; their corresponding sources and
  licenses accompany each Android release.

### License

Lótus AI is proprietary software. All rights reserved by the author. The
source code is private and is not published in this repository; downloading
the APK from Releases does not grant rights to copy, modify or redistribute
the app. Third-party components included in the app remain under their own
licenses (see the copyleft note above).

---

## Português

### O que é o Lótus

O Lótus AI é um aplicativo Android (Android 12+) que leva um agente de IA
autônomo para o seu celular. O agente conversa com respostas em streaming,
roda comandos reais em um ambiente Linux real no aparelho, cria e edita
arquivos, controla um navegador integrado, chama servidores MCP e plugins, e
pede sua confirmação antes de qualquer coisa sensível. A interface é em
português (pt-BR).

O app nunca finge resultados: as respostas vêm de provedores que você
configura, os comandos rodam em ambientes que você autoriza, os diagnósticos
de modelos refletem verificações reais, e capacidades indisponíveis são
mostradas como indisponíveis em vez de simuladas.

### Funcionalidades

#### Chat

- Respostas em streaming em tempo real, com cancelar, regenerar, editar,
  copiar e compartilhar.
- Histórico de conversas com busca, fixar, renomear e excluir; agrupado no
  drawer lateral (fixadas / hoje / ontem / últimos 7 dias / anteriores).
- Exportar conversa em Markdown; ações das mensagens só quando precisa;
  auto-scroll que só acompanha quando você já está perto do fim, com botão
  "ir para o fim".
- Anexos pelo botão **+**: câmera, fotos, vídeos e arquivos.
- Transcrição de voz e leitura de documentos (incluindo extração de texto de
  PDF).
- Um chip minimalista e recolhido mostra a atividade de ferramentas/MCP; os
  detalhes expandem ao tocar, sem barras permanentes ocupando a tela.
- Indicador de uso de contexto baseado em dados reais de tokens, quando o
  provedor os informa.

#### Provedores de IA

- Endpoints **OpenAI Compatible** e **Anthropic Compatible**, além de suporte
  integrado a Groq, OpenAI, Gemini, Anthropic, DeepSeek, Mistral, OpenRouter,
  NanoGPT, Kilo Gateway, OpenCode, Litepod e provedores personalizados.
- Adicionar, editar e remover provedores com chave de API, URL base e headers;
  importar e exportar configurações de provedores (chaves nunca são
  exportadas).
- Diagnóstico real de modelos: ✅ funcionando, ❌ falhando, ⏳ verificando —
  baseado em sondagens reais e leves, nunca simulado.
- Botão **"Conseguir token/chave"** levando direto ao site oficial do
  desenvolvedor do provedor.
- Login interativo pelo navegador onde o provedor oferece isso oficialmente:
  o Kilo Gateway usa o fluxo de dispositivo oficial (o mesmo mecanismo do
  `kilo auth login`, com prova DPoP — nenhum endpoint inventado), e OpenRouter
  e NanoGPT entram via PKCE. Provedores que só oferecem chave de API para
  terceiros continuam com chave manual, e o app diz isso honestamente.

#### Terminal e Linux no celular (LótusCode + PRoot)

- Ambiente PRoot real no Android — **não** é root do aparelho e não exige
  root. Roda dentro dos limites de segurança do Android.
- Alpine Linux é a distribuição inicial; dá para instalar ou importar outras
  distribuições PRoot (incluindo imagens rootfs locais), renomear, exportar,
  verificar integridade/espaço, escolher a pasta de armazenamento, definir
  variáveis de ambiente por distribuição e trocar de distribuição sem perder
  arquivos.
- Terminal ao vivo dentro do chat (expansível/recolhível) mostrando comando,
  ambiente, diretório de trabalho, saída em tempo real, erros e resultado
  final.
- O agente roda comandos reais, inspeciona saída e erros, instala
  dependências, executa scripts/testes e cria, edita, move e exclui arquivos.
- Proteção contra comandos perigosos: operações potencialmente destrutivas ou
  privilegiadas exigem confirmação explícita, e os comandos destrutivos mais
  graves são bloqueados por política antes de rodar.
- Ambientes remotos também: SSH e ponte WebSocket (`lotus-bridge`).

#### Navegador integrado

- Um navegador dentro do app que a IA controla: navegar, ler o texto da
  página, clicar, preencher formulários e enviar — com confirmação nas ações,
  e o agente nunca preenche campos de senha.
- Cartão de navegador ao vivo no chat, com URL, título, estado e histórico de
  ações.

#### MCP, plugins, agentes, skills e menções

- **MCP (Model Context Protocol)**: servidores locais e remotos, conectar /
  desconectar, autenticação, ferramentas, recursos e prompts, reiniciar e
  remover — respeitando os limites do Android (veja Limitações).
- **Plugins** com ferramentas reais registradas, ativar/desativar,
  configuração e verificação de permissões — não é só uma lista de links.
- **Agentes personalizados** com instruções próprias, provedor/modelo,
  ferramentas e servidores MCP associados, permissões e histórico de execução.
- **Menções com `@`** resolvem para agentes, ferramentas, plugins, servidores
  MCP e integrações reais, com autocomplete e respostas honestas de
  "indisponível".
- **Sistema de skills por `/`**: digite `/` para escolher uma skill; uma skill
  pode ativar vários servidores MCP e vários agentes ao mesmo tempo.

#### Loja e conectores

- Loja integrada de skills, plugins, servidores MCP e agentes, com busca na
  internet no Registro MCP oficial integrada à barra de pesquisa e estado
  "Instalado" real e persistente (sem instalar duplicado).
- Tela de conectores de apps (Google, Microsoft 365, Notion e outros) com
  estados honestos de configuração — nada aparece como conectado sem estar de
  verdade. GitHub, Kilo Gateway e Qoder Cloud Agents são integrações nativas.
- Integração com GitHub: perfil, repositórios, issues, branches, commits e
  navegação de arquivos, além de ferramentas do agente para ler arquivos e
  criar issues (com confirmação).
- Qoder Cloud Agents via Personal Access Token, validado na API oficial da
  Qoder.

#### Shizuku

- Integração com o [Shizuku](https://shizuku.rikka.app/) para permissão em
  nível ADB sem root (o Shizuku precisa estar instalado e ativado no celular;
  o Lótus usa a permissão quando ela está disponível).
- Comandos elevados do agente são opt-in (desligados por padrão), exigem
  confirmação por comando no chat, e uma política bloqueia comandos
  destrutivos mesmo se aprovados.

#### Integração com o Android

- Tela de **Permissões** mostrando a finalidade e o estado atual de cada
  permissão; permissões são pedidas só quando você acessa a funcionalidade
  correspondente, nunca todas na primeira abertura.
- Câmera, seletores de fotos/vídeos/arquivos (seletores oficiais do Android —
  sem acesso irrestrito ao armazenamento), notificações de tarefas longas,
  tarefas agendadas, memória controlada pelo usuário (ver/editar/excluir, no
  aparelho), backup/restauração, bloqueio do app por biometria/PIN, widget na
  tela inicial, compartilhar para o Lótus e verificação de atualização com
  download direto do novo APK.
- **Modo Yolo** (aprovação automática) é opt-in e desligado por padrão, com
  aviso de risco; exclusões na interface e a confirmação pra sair continuam
  pedindo.
- **Manter em segundo plano** (foreground service) é opt-in e desligado por
  padrão, para tarefas longas terem menos chance de se perder — com os
  limites honestos do Android.
- Confirmar pra sair, para o botão voltar não te jogar pra fora do app sem
  querer.

#### Interface

- Design system próprio, temas claro e escuro, paleta violeta escura com
  dourado só no detalhe, drawer com histórico de conversas e destinos do
  Explorar, e animações suaves. Usabilidade inspirada em apps agentic
  modernos, com identidade visual própria do Lótus — sem marca ou recursos
  copiados.

### Como funciona

- **Flutter + Dart** é a base do app, com design system próprio do Lótus e
  componentes reutilizáveis. Kotlin é usado para integração profunda com o
  Android via platform channels quando necessário.
- Os **provedores** ficam isolados da interface: adaptadores de streaming para
  os protocolos OpenAI Compatible, Anthropic Compatible e Gemini, além do
  fluxo de dispositivo do Kilo Gateway.
- O **PRoot** roda um userland Linux real (Alpine por padrão) dentro do
  armazenamento privado do app; agente, terminal e chat se comunicam por uma
  camada de streaming de eventos, então a saída do terminal aparece ao vivo no
  chat.
- Servidores **MCP**, plugins, agentes e skills compartilham um registro
  central de capacidades, usado pelo chat, pelas menções `@` e pelas skills
  `/`.
- Chaves de API e tokens ficam no armazenamento seguro do aparelho, nunca no
  banco de dados do app e nunca em logs.

### Requisitos e instalação

- **Android 12 ou mais novo**, aparelho arm64.
- O Lótus é distribuído como APK fora da Play Store (sideload): baixe o APK
  nas [Releases](https://github.com/ruandiego809-dot/lotus-app/releases) deste
  repositório e instale, permitindo a instalação pelo navegador/gerenciador
  de arquivos quando o Android pedir.
- O `targetSdk` do app é 28 de propósito: a partir do Android 10, o sistema
  bloqueia `execve()` de arquivos dentro do diretório privado do app quando
  `targetSdk > 28` (W^X), e o PRoot precisa executar os binários do rootfs que
  ficam ali. O app roda em Android 12+ via sideload, em modo de
  compatibilidade, mas isso inviabiliza a publicação na Play Store — por isso
  a distribuição é por APK.
- Você precisa de pelo menos um provedor de IA configurado (chave de API ou
  login interativo) para conversar. O ambiente Linux é baixado no primeiro
  uso, depois da sua confirmação.

### Segurança e limitações honestas

- Chaves e tokens ficam em armazenamento seguro; segredos nunca são enviados
  ao modelo nem registrados em log.
- Nada de respostas simuladas nem endpoints inventados: diagnósticos e fluxos
  de autenticação refletem o funcionamento real dos provedores.
- Ações destrutivas exigem confirmação explícita (a menos que você ligue
  deliberadamente o modo Yolo, desligado por padrão e que mesmo assim não
  fura a confirmação por comando do Shizuku nem as exclusões na interface).
- **PRoot não é root.** Ele não faz o que o root de verdade faz; roda um
  userland Linux dentro da sandbox do app no Android.
- **`targetSdk 28`** (necessário para o PRoot) significa nada de Play Store; a
  instalação é por APK via sideload.
- **MCP via stdio não roda no Android** (não há `npx`/`node` no celular):
  servidores stdio aparecem nos resultados de busca com o motivo concreto de
  não poderem ser instalados, além de opções para abrir o projeto ou copiar a
  configuração para um computador. Servidores MCP Streamable HTTP instalam
  normalmente.
- Alguns conectores (Google, Microsoft 365, Notion, Slack, Canva, Figma,
  Atlassian, HubSpot) precisam de credenciais OAuth que só o dono do app pode
  criar; o app mostra o estado real de configuração em vez de fingir que estão
  conectados.
- PRoot e libtalloc são componentes copyleft; os fontes e licenças
  correspondentes acompanham cada release Android.

### Licença

O Lótus AI é um software proprietário. Todos os direitos reservados ao
autor. O código-fonte é privado e não é publicado neste repositório; baixar
o APK nas Releases não concede direitos de copiar, modificar ou redistribuir
o app. Componentes de terceiros incluídos no app permanecem sob suas
próprias licenças (veja a nota copyleft acima).
