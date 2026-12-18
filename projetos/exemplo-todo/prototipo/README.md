# Lista de tarefas: protótipo

Protótipo de uma lista de tarefas com duas etapas, **A fazer** e **Feito**, e um botão para **limpar o que está feito**. É o exemplo de protótipo do template, e nasce do pitch do projeto `exemplo-todo` (`../exemplo-todo.md`). **Todos os dados são fictícios.**

Stack padrão do template: React + Vite + TypeScript, API Node e SQLite (`node:sqlite`, embutido no Node). Requer Node 22.24, 24.24 ou 26.15.1 ou mais novo.

## Como rodar

```bash
npm ci
npm run dev
```

- A API sobe em `http://localhost:3001` e a interface em `http://localhost:5173` (o Vite escolhe a próxima porta livre se ela estiver ocupada). As duas só aceitam conexões deste computador.
- `npm ci` instala exatamente as versões do `package-lock.json`. Use `npm install` só para adicionar ou atualizar uma dependência, de propósito.
- O banco fica em `data/todo.db` e é criado com os dados de exemplo na primeira vez. O botão **Reiniciar dados de exemplo** volta tudo ao início.
- `npm test` roda os testes das regras e da API (Vitest), `npm run typecheck` confere os tipos e `npm run build` gera a versão para publicar.
- `npm run test:e2e`, `npm run demo` e `npm run capturas` rodam as **jornadas no navegador** (Playwright, veja abaixo). Elas sobem a própria API e a própria interface, em outras portas (3101 e 5273) e com outro banco, então **não atrapalham** quem está com o `npm run dev` aberto.

## Jornadas de validação (Playwright)

As jornadas em `e2e/` repetem, no navegador, o que a pessoa faz na tela. Usam o **Chrome que já está instalado** (sem baixar outro navegador).

| Comando | O que faz |
| :--- | :--- |
| `npm run test:e2e` | Roda as 6 jornadas: a principal (anotar, concluir e limpar), tarefa sem título, devolver uma tarefa feita, cancelar a confirmação, o botão desligado e o catálogo do design system |
| `npm run demo` | Grava a jornada principal em um **vídeo de demonstração narrado**: `demo/demo.mp4` (1280x720) e `demo/cenas.json`, que o vídeo em cenas usa. Veja "Vídeo de demonstração" abaixo |
| `npm run capturas` | Refaz as quatro imagens dos slides, em `../imagens/`, a partir da mesma jornada. Rode de novo sempre que a tela mudar |
| `npm run capturas:mobile` | As mesmas quatro imagens com a **tela de um celular** (390x844, densidade 3x), em `../imagens/*-mobile.png`. Mostram a página inteira rolada, porque no layout estreito as colunas ficam uma embaixo da outra |
| `npm run quadros` | Tira um quadro de cada vídeo (o do passo "anotar") e os junta, lado a lado, em `../imagens/09-videos.png`, para os slides. Rode `npm run demo:todos` antes |
| `npm run demo:vertical` | O mesmo vídeo narrado em **9:16** (1080x1920), com a interface no layout de celular: `demo/demo-vertical.mp4`. `npm run demo:todos` gera os dois vídeos |

Os resultados em `test-results/` e o vídeo em `demo/` não vão para o git.

### Vídeo de demonstração (`npm run demo`)

A jornada é gravada com **legendas** em que as palavras acendem no ritmo da voz, o **nome do passo** no canto, **zoom** no que está sendo feito, um **cursor** que aparece e faz uma "onda" no clique, e **voz**. Leva cerca de um minuto para ser gravada e usa o `ffmpeg` para montar o MP4. Depois, na raiz do repositório, `node tools/build.js projetos/exemplo-todo` junta a jornada a cartões animados (a abertura, o cenário e a chamada) no **vídeo em cenas**: `out/exemplo-todo-video.mp4` e `out/exemplo-todo-video-9x16.mp4`, com as legendas em `.srt`.

- **O roteiro** é `../exemplo-todo-video.md`: cada `###` é uma cena, e as de `**Cena:** jornada` são gravadas aqui, na ordem do Markdown, com a ação de mesmo `**Trecho:**` em `e2e/demo.spec.ts` (`ACOES`: protótipo, anotar, andar, limpar e fim) e o `**Zoom:**` pedido. O texto de `> Narração:` vira a legenda e a voz (o `e2e/narracao.ts` lê o Markdown). Edite o Markdown para mudar o que o vídeo diz.
- **A voz** vem, nesta ordem: de um **áudio seu** em `narracao/<trecho>.wav` (ou `.mp3`, `.m4a`, `.aiff`, `.ogg`), de um **programa de voz sintética à sua escolha** (variável `TTS_COMANDO`, o caminho no Windows e no Linux), da **voz em português do macOS** (`say`, a `Luciana`), ou **nenhuma**: nesse caso o vídeo sai só com legendas. O ritmo da jornada acompanha a duração de cada trecho.
- **A sua voz, de uma vez só:** grave tudo em `narracao/voz.wav`, lendo os trechos na ordem e com pelo menos um segundo de silêncio entre eles, e rode `npm run dividir`. Ele corta um arquivo por trecho. Depois, `npm run demo`.
- **A confirmação do navegador** não aparece em gravações, então a pergunta do botão de limpar vai na legenda.
- **A sincronia** é feita por uma faixa magenta que a página pisca no começo e que é cortada do vídeo final.
- **Sem o `ffmpeg`**, o vídeo (só com legendas) fica em `demo/demo.webm`.
- A voz sintetizada do sistema serve para esboçar; para um vídeo de verdade, grave a sua voz nos arquivos de `narracao/`.
- **Precisa do `ffmpeg`.** O passo a passo completo (instalação, gravar a própria voz, Windows e Linux, o que vai para o git) está em `guias/app-video-demonstracao.md`, na raiz do repositório.

## O que o protótipo valida

- **O fluxo:** anotar uma tarefa, concluir, voltar para "A fazer" e limpar o que está feito.
- **As regras:** o título é obrigatório e vai até 120 caracteres; a tarefa pode mudar de etapa nos dois sentidos; ao concluir, guarda-se quando; **limpar remove só o que está em "Feito"**. Tudo em `src/domain/rules.ts`.
- **O botão de limpar:** pede confirmação e diz quantas tarefas vão embora, porque não há como desfazer. Fica desligado quando não há nada feito.
- **A ordem:** "A fazer" mostra as mais antigas primeiro; "Feito", as concluídas mais recentemente primeiro.

## O que ele não valida

Desempenho com muitas tarefas, várias pessoas usando ao mesmo tempo, login, sincronização entre aparelhos e acessibilidade completa. Isso só aparece em um produto de verdade. As jornadas cobrem o fluxo no Chrome, e não outros navegadores.

## Arquitetura (para facilitar a troca)

| Camada | Onde | Observação |
| :--- | :--- | :--- |
| Regras do negócio | `src/domain/rules.ts` | Funções puras em TypeScript, sem banco nem tela. Testadas |
| Contrato de dados | `TodoGateway` em `src/domain/board.ts` | A tela só conhece este contrato |
| SQLite | `server/sqliteRepository.ts` | Uma implementação do contrato. Chaves UUID e etapas como enumeração, para facilitar a migração |
| API HTTP | `server/app.ts` | Só conhece o contrato |
| Interface | `src/` | Cliente HTTP (`src/api.ts`) que cumpre o mesmo contrato |
| Design system | `src/ui/` e `src/tokens.css` | Componentes e tokens, descritos abaixo |

Para trocar o banco, escreve-se outra implementação de `TodoGateway`, e as telas não mudam.

## Design system (mini)

O protótipo tem um design system pequeno, em duas partes, e **a identidade vem do tema** do projeto (`temas/exemplo-todo/`), a mesma dos documentos e dos slides.

| Parte | Onde | O que faz |
| :--- | :--- | :--- |
| **Tokens** | `src/tokens.css` | Cor, fonte, raio, sombra, espaçamento, escala de tipo, alvo de toque e movimento, **gerados do tema** por `npm run tokens` (`tools/tema-tokens.js`). Não se edita à mão. Incluem o verde escuro e o destaque que os slides, o carrossel e o vídeo usam, e o tema pede cantos de 8 px (`"tokens": { "raio": 8 }`) |
| **Componentes** | `src/ui/` | `Botao` (variantes padrão, primário, perigo e discreto), `Campo` (rótulo, campo e ação ao lado), `Cartao` (bloco e item), `EstadoVazio` e `Alerta`. Só usam os tokens: nenhuma cor, raio, espaço ou duração escritos à mão. Os botões e os itens têm transições curtas, que respeitam `prefers-reduced-motion` |
| **Layout** | `src/styles.css` | Só a organização da página (grade e margens) |

- **Trocar de marca** é trocar o `"tema"` no `projeto.json` do projeto e rodar `npm run tokens`. Os componentes não mudam.
- **Cor de ação com contraste garantido:** o texto branco de um botão preenchido precisa de 4,5:1 com o fundo. O gerador escurece a cor do tema só até chegar lá (aqui, de `#1F8A70`, que tem 4,26:1, para `#1E846B`, que tem 4,60:1) e avisa se algum par de cores do tema fica abaixo disso.
- **Acessibilidade:** foco visível em tudo que se opera, rótulo sempre visível no campo, erro anunciado a leitores de tela (`role="alert"`) e alvo de toque de pelo menos 44 px no celular (ou em tela estreita).
- `npm run tokens:conferir` (que o `npm run build` já roda) falha se o `tokens.css` não estiver em dia com o tema.
- **Catálogo:** com o `npm run dev`, abra `/ds` (por exemplo, `http://localhost:5173/ds`). Ele abre com as **camadas**: cada token, de onde vem no tema e quais componentes e telas o usam (veja o modelo em `guias/app-design-system.md`). Depois, mostra cada token (cores, espaçamento, tipo, forma e movimento) e o contraste dos pares de cores, e cada componente nos seus estados (a imagem fica em `../imagens/05-design-system.png`). Só existe no desenvolvimento: o `npm run build` não o inclui. Uma jornada confere que todo par de cores passa no contraste mínimo e que a cadeia tema → token → componente aparece (a cor de ação vem da primária e é usada pelo botão).
- **PDF:** `npm run ds:pdf` sobe o Vite numa porta só dele (5293), abre o `/ds` no Chrome e o imprime em `../out/exemplo-todo-design-system.pdf` (A4 deitado, com as cores e um cabeçalho com o projeto, o tema e a data). É o documento para compartilhar o design system; fica no `out/`, fora do git, e se refaz quando o tema ou os componentes mudarem.

## Dados de exemplo

`server/sample.ts` tem 8 tarefas fictícias: 5 em "A fazer" e 3 em "Feito". As três feitas existem para você experimentar o botão **Limpar feitas**.

## Segurança e versões

- **Nenhum segredo.** O protótipo não usa serviço externo, e a IA é simulada. As variáveis de ambiente aceitas (portas, caminho do banco) estão em `.env.example`, e nenhuma é segredo. Não crie um `.env` com chave de serviço: se um dia for preciso, ela entra só em tempo de execução (veja `guias/app-seguranca.md`, na raiz do repositório).
- **A API é só local.** Ela não tem login, então escuta só em `127.0.0.1`, recusa um `Host` que não seja `localhost` (403), aceita POST só com `application/json` (415), limita o corpo a 16 KB (413) e não devolve a mensagem interna de um erro 500. Os testes de API (`server/todo.test.ts`) conferem cada regra. Hospedar o protótipo é outra decisão (veja `guias/app-seguranca.md`).
- **Verificação:** `npm run verificar` procura segredos nos arquivos e confere o `.gitignore`, o lockfile e o `engines`. `npm run verificar:rede` também consulta o calendário do Node e roda `npm audit` e `npm outdated`.

| O que | Versão | Verificado em |
| :--- | :--- | :--- |
| Node (testado) | 26.15.1 (o `engines` exige 22.24, 24.24 ou 26.15.1 ou mais novo) | 18/12/2026 |
| `npm audit` | nenhuma vulnerabilidade conhecida | 18/12/2026 |
| Vite | 8.4.4, por causa do CVE-2026-140097 (servidor de desenvolvimento exposto na rede) | 18/12/2026 |
| Dependências | 8 atualizações pequenas disponíveis, nenhuma de versão maior | 18/12/2026 |

O piso do Node deixa de fora as versões com falha conhecida, entre elas o CVE-2026-143945 (`JSON.parse`, linha 26 até a 26.15.0). O `verificar:rede` avisa que o `esbuild` e o `fsevents` rodam script na instalação, o que é esperado. Não exponha o servidor do Vite na rede (`--host` ou `server.host`).

## Pendências conhecidas

- Não há como editar o título nem apagar uma tarefa só: são decisões de escopo do pitch (fora de escopo).
- A confirmação do botão de limpar usa a caixa do navegador (`window.confirm`), que é simples e basta para validar o fluxo.
