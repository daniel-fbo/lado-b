# North Star: Lado B

Guia técnico do projeto: escopo, arquitetura, fases e fluxo de trabalho.

**Sumário**

1. [Escopo](#1-escopo)
2. [Arquitetura](#2-arquitetura)
3. [Tecnologias](#3-tecnologias)
4. [Fases](#4-fases)
5. [Fluxo de trabalho](#5-fluxo-de-trabalho)

---

## 1. Escopo

O Lado B é uma plataforma self-hosted de streaming de música. Cada usuário mantém um acervo privado, acessível pelo aplicativo Android e pela web, com reprodução offline no Android.

| Dentro | Fora |
|---|---|
| Autenticação e sessões por dispositivo | Login social, recuperação de senha por e-mail |
| Upload retomável, metadados e capas | Edição de áudio |
| Conversão para HLS e streaming adaptativo | Transmissão ao vivo |
| Acervo, busca e playlists | Recomendações, letras, recursos sociais |
| Aplicativo Android com downloads | iOS, publicação em loja de aplicativos |
| Player web | Reprodução offline na web |
| Monólito com worker separado | Microsserviços, Kubernetes |

## 2. Arquitetura

- **API:** atende os clientes, aplica as regras de acesso e registra tarefas.
- **Worker:** executa as tarefas demoradas, como extração de metadados e conversão. Usa o mesmo código da API, em outro processo.
- **PostgreSQL:** armazena os dados, a fila de tarefas e o registro de mudanças da sincronização.
- **Armazenamento:** guarda os arquivos originais, as capas e os segmentos HLS em disco.
- **Clientes:** o Android mantém uma cópia local dos dados; a web depende de conexão.

### Princípios

- Tarefas em segundo plano são idempotentes, pois podem ser executadas mais de uma vez.
- Todo acesso a dados é restrito ao usuário autenticado.
- O arquivo original nunca é alterado. As demais versões podem ser geradas novamente.
- Entidades de banco não são expostas pela API.
- Migrações já aplicadas não são editadas.

## 3. Tecnologias

| Tecnologia | Papel |
|---|---|
| Kotlin e Java 21 | Linguagem e plataforma do servidor |
| Spring Boot e Spring Security | API, configuração e autenticação |
| PostgreSQL e Flyway | Dados, busca, fila e versionamento do esquema |
| FFmpeg | Leitura e conversão de áudio |
| Jetpack Compose | Interface do aplicativo Android |
| Media3 | Reprodução e downloads no Android |
| Room e WorkManager | Dados locais e sincronização em segundo plano |
| TypeScript e hls.js | Player web |
| JUnit e Testcontainers | Testes unitários e de integração |
| Docker e GitHub Actions | Ambiente, entrega e integração contínua |

As versões são definidas nas issues de fundação.

## 4. Fases

As fases 1 a 3 formam a primeira versão utilizável: envio, processamento e reprodução pelo Android.

### Fase 1: Base

| Issue | Responsável | Depende de |
|---|---|---|
| [#1 Servidor: criar a fundação](https://github.com/daniel-fbo/lado-b/issues/1) | João | — |
| [#2 Android: criar a fundação do aplicativo](https://github.com/daniel-fbo/lado-b/issues/2) | Daniel | — |

### Fase 2: Processamento e streaming

| Issue | Responsável | Depende de |
|---|---|---|
| [#3 API: implementar contas e autenticação](https://github.com/daniel-fbo/lado-b/issues/3) | Daniel | #1 |
| [#4 API: implementar o acervo](https://github.com/daniel-fbo/lado-b/issues/4) | João | #1, #3 |
| [#5 API: implementar upload retomável](https://github.com/daniel-fbo/lado-b/issues/5) | João | #3, #4 |
| [#6 Servidor: implementar a fila de tarefas](https://github.com/daniel-fbo/lado-b/issues/6) | João | #1 |
| [#7 Áudio: extrair metadados e capas](https://github.com/daniel-fbo/lado-b/issues/7) | Daniel | #5, #6 |
| [#8 Áudio: converter para HLS](https://github.com/daniel-fbo/lado-b/issues/8) | João | #5, #6 |
| [#9 API: implementar o streaming autorizado](https://github.com/daniel-fbo/lado-b/issues/9) | Daniel | #3, #5 |
| [#10 API: implementar a busca](https://github.com/daniel-fbo/lado-b/issues/10) | Daniel | #4 |

### Fase 3: Aplicativo Android

| Issue | Responsável | Depende de |
|---|---|---|
| [#11 Android: implementar login, acervo e busca](https://github.com/daniel-fbo/lado-b/issues/11) | Daniel | #2, #3, #4, #5, #10 |
| [#12 Android: implementar o player em segundo plano](https://github.com/daniel-fbo/lado-b/issues/12) | João | #2, #9 |

### Fase 4: Offline e sincronização

| Issue | Responsável | Depende de |
|---|---|---|
| [#13 API: implementar playlists](https://github.com/daniel-fbo/lado-b/issues/13) | João | #4 |
| [#14 API: implementar a sincronização](https://github.com/daniel-fbo/lado-b/issues/14) | Daniel | #13 |
| [#15 Android: implementar playlists offline](https://github.com/daniel-fbo/lado-b/issues/15) | João | #11, #13, #14 |
| [#16 Android: implementar downloads offline](https://github.com/daniel-fbo/lado-b/issues/16) | Daniel | #8, #9, #12 |

### Fase 5: Web e entrega

| Issue | Responsável | Depende de |
|---|---|---|
| [#17 Web: implementar login, acervo e busca](https://github.com/daniel-fbo/lado-b/issues/17) | João | #3, #4, #5, #10 |
| [#18 Web: implementar o player](https://github.com/daniel-fbo/lado-b/issues/18) | Daniel | #8, #9, #17 |
| [#19 Infra: preparar a entrega](https://github.com/daniel-fbo/lado-b/issues/19) | Daniel | #1, #8, #9 |
| [#20 Qualidade: executar testes de falha e carga](https://github.com/daniel-fbo/lado-b/issues/20) | João | #6, #8, #9, #19 |

### Redução de escopo

Se necessário, as funcionalidades são adiadas nesta ordem:

1. Web: #17 e #18
2. Sincronização e playlists offline: #14 e #15

### Critérios comuns a todas as issues

- [ ] A aplicação inicia do zero e os testes passam.
- [ ] As regras novas têm testes.
- [ ] As requisições novas estão em `http/`.
- [ ] As decisões relevantes estão em `docs/decisoes/`.

## 5. Fluxo de trabalho

### Git

Há duas branches permanentes:

- **`main`:** só recebe fases concluídas, sempre por Pull Request vindo da `dev`.
- **`dev`:** reúne as issues da fase em andamento.

1. Atualize a `dev` e crie a branch a partir dela, como `feat/fila-de-tarefas`.
2. Faça commits pequenos, cada um com uma mudança que faça sentido sozinha.
3. Abra um PR para a `dev`, com referência à issue. O outro integrante revisa.
4. Após o merge, apague a branch e marque as tarefas concluídas na issue.
5. Ao concluir a fase, abra um PR da `dev` para a `main` com `Closes #N` para cada issue. Use **merge commit**, não squash, para as duas branches não divergirem.

### Política de commits

Formato: `tipo: descrição`, tudo em letras minúsculas.

| Tipo | Quando usar | Exemplo |
|---|---|---|
| `feat` | Funcionalidade nova | `feat: cria endpoint de playlists` |
| `fix` | Correção de erro | `fix: corrige offset do upload` |
| `test` | Criação ou ajuste de testes | `test: cobre refresh token reutilizado` |
| `doc` | Documentação | `doc: explica como rodar o projeto` |
| `infra` | Docker, CI e deploy | `infra: adiciona postgres ao compose` |
| `chore` | Manutenção, dependências e refatoração | `chore: atualiza o .gitignore` |

### Registro de decisões

Quando houver mais de um caminho razoável, crie um arquivo curto em `docs/decisoes/` com o **contexto**, as **opções**, a **escolha** e as **consequências**.
