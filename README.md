# Lado B

Plataforma **self-hosted de streaming de música**. O servidor recebe arquivos de áudio, extrai os metadados, converte para HLS e transmite para um aplicativo Android e um player web, com reprodução offline e sincronização entre dispositivos.

## Funcionalidades previstas

- Cadastro e autenticação com JWT e refresh token rotativo
- Upload retomável de MP3, FLAC, M4A e OGG
- Extração de metadados e capas
- Conversão para HLS em várias qualidades, com volume normalizado
- Streaming adaptativo com URLs assinadas
- Busca tolerante a erros de digitação
- Playlists com edição offline e sincronização entre dispositivos
- Aplicativo Android com reprodução em segundo plano e downloads
- Player web

## Arquitetura

```
Android ─┐                 ┌─ PostgreSQL (dados e fila de tarefas)
         ├─ HTTP ─ API ────┤
Web ─────┘                 └─ armazenamento de arquivos
                                      │
                    worker (FFmpeg) ──┘
```

1. O cliente envia o arquivo original, que é armazenado sem alterações.
2. A API registra tarefas de processamento em uma fila no PostgreSQL.
3. O worker extrai os metadados e gera os segmentos HLS.
4. O cliente reproduz os segmentos por URLs assinadas ou os armazena para uso offline.

A API e o worker compartilham o mesmo código e são executados como processos separados.

## Estrutura

Organização por funcionalidade (*package by feature*):

```
servidor/src/main/kotlin/dev/ladob/
├── auth/         # usuários, login e tokens
├── library/      # artistas, álbuns e faixas
├── upload/       # recebimento de arquivos
├── metadata/     # leitura de metadados e capas
├── search/       # busca
├── playlist/     # playlists
├── sync/         # sincronização entre dispositivos
├── streaming/    # entrega de áudio e URLs assinadas
├── transcoding/  # conversão para HLS
├── jobs/         # fila de tarefas em segundo plano
├── config/       # segurança e configuração
└── common/       # tratamento de erros e utilitários
servidor/src/main/resources/db/migration/   # migrações Flyway
android/app/src/main/kotlin/dev/ladob/app/
├── auth/  library/  player/  playlist/
└── download/  sync/  network/
web/              # player web
docs/decisoes/    # registro de decisões
http/             # requisições de exemplo
```

## Stack

- **Servidor:** `Kotlin` · `Java 21` · `Spring Boot` · `Spring Security` · `PostgreSQL` · `Flyway` · `FFmpeg`
- **Android:** `Kotlin` · `Jetpack Compose` · `Media3` · `Room` · `WorkManager`
- **Web:** `TypeScript` · `hls.js`
- **Qualidade e infraestrutura:** `Gradle` · `JUnit` · `Testcontainers` · `Docker` · `GitHub Actions`

## Documentação

- [Guia do projeto](North_Star.md): escopo, fases, fluxo no Git e política de commits
- [Issues](https://github.com/daniel-fbo/lado-b/issues)

## Autores

[Daniel Filipe](https://github.com/daniel-fbo) e [João Cordeiro](https://github.com/nbg-cordeiro).
