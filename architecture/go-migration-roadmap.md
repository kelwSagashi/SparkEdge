# SparkEdge: Roadmap de Migração para Go

## Objetivo

Criar uma nova versão do SparkEdge em Go em um repositório separado, preservando o frontend atual em Vite e migrando de forma controlada os módulos de banco de dados, CLI, core, servidor REST, execução de scripts Python e integrações de infraestrutura.

Este documento descreve a avaliação da base atual e a sequência recomendada para executar a reescrita sem perder comportamento funcional.

## Leitura da base atual

O monorepo atual está organizado em pacotes TypeScript:

- `packages/frontend`: interface Vite/React que deve ser reaproveitada.
- `packages/cli`: concentra servidor HTTP, autenticação, comandos, execução de instâncias, scripts, filas, MQTT e parte do domínio.
- `packages/core`: concentra MQTT, ciclo de vida, provisionamento e estatísticas.
- `packages/db`: concentra schema, seeds e repositórios.
- `packages/@spark-edge/di`: injeção de dependência e wiring.

Conclusão prática:

- O frontend pode ser preservado quase integralmente.
- O backend precisa ser refeito em um repositório Go separado, com arquitetura por camadas.
- A migração deve ser incremental, com contratos estáveis entre frontend e backend.

## Ajustes de premissa

Os pontos abaixo corrigem suposições anteriores e devem orientar a migração:

- O banco principal do SparkEdge é `sqlite` local, não Postgres.
- Integrações com outros bancos e serviços existem como providers e drivers dentro do sistema, mas não substituem o banco principal.
- A execução de scripts Python deve passar pelo ecossistema `sparkit`, que padroniza entrada, saída e comunicação dos scripts.
- O MQTT do ecossistema é feito com EMQX.
- O repositório de destino para Go deve ser novo, para evitar acoplamento com o legado TypeScript.

## O que deve ser preservado

- Layout, navegação e componentes principais do frontend Vite.
- Regras funcionais já validadas na aplicação atual.
- Estrutura conceitual do domínio: usuários, projetos, servidores, instâncias, credenciais, tags, execuções e scripts.
- Integrações externas que já fazem parte do comportamento esperado, desde que tenham equivalente em Go.

## O que deve ser reescrito

- Persistência e acesso ao banco.
- API REST.
- CLI e comandos locais.
- Execução de scripts Python via `sparkit`.
- Agendamento, fila e rotinas assíncronas.
- MQTT e integração com o broker EMQX.
- Autenticação e autorização.
- Serviços de fallback e sincronização local.

## Arquitetura alvo sugerida

Estrutura Go recomendada:

- `cmd/sparkedge-api`: servidor REST.
- `cmd/sparkedge-cli`: utilitários de linha de comando.
- `internal/domain`: entidades e regras de negócio.
- `internal/app`: casos de uso.
- `internal/infra/db`: conexões, migrações e repositórios.
- `internal/infra/mqtt`: cliente, tópicos, subscribe/publish e reconexão.
- `internal/infra/python`: execução controlada de scripts Python via `sparkit`.
- `internal/infra/auth`: JWT, sessão e permissões.
- `internal/infra/scheduler`: tarefas assíncronas e jobs.
- `web/` ou reaproveitamento do pacote `packages/frontend`.

Recomendação:

- Manter o frontend separado no começo.
- Substituir o backend por Go antes de tentar consolidar todo o monorepo.
- Somente depois avaliar se o Turbo continua útil ou se será reduzido ao frontend e ferramentas auxiliares.

## Mapa de migração por módulo

| Origem atual | Responsabilidade | Destino em Go |
| --- | --- | --- |
| `packages/db` | schema, seed, repositórios SQLite | `internal/infra/db` |
| `packages/core` | MQTT, provisionamento, stats, lifecycle | `internal/infra/mqtt` + `internal/app` + `internal/domain` |
| `packages/cli` | API, comandos, instâncias, scripts, auth, controllers | `cmd/sparkedge-api`, `cmd/sparkedge-cli`, `internal/app` |
| `packages/@spark-edge/di` | composição de dependências | wiring nativo em Go |
| `packages/frontend` | UI Vite/React | reaproveitado com client novo |

## Providers e drivers

Os drivers em `packages/cli/src/instances/drivers` mostram que o sistema trata integrações externas como conectores configuráveis, não como o banco principal.

Drivers identificados:

- `http`
- `postgres`
- `mongo`
- `supabase`
- `googlesheets`
- `firebase`

Leitura correta do papel desses drivers:

- eles representam destinos ou fontes externas de dados;
- cada instância pode usar credenciais e configurações próprias;
- o usuário conecta serviços externos através desses providers/drivers;
- os dados coletados pelas instâncias podem ser enviados para esses destinos;
- a implementação em Go deve preservar esse conceito de adaptadores plugáveis.

Implicação para o rewrite:

- manter uma abstração de `provider`, `driver` ou `adapter`;
- registrar os conectores por tipo;
- permitir descoberta e validação de schema quando aplicável;
- tratar cada integração como um plugin de infraestrutura, não como substituto do sqlite local.

## Pipeline de requisição e resposta

O servidor atual tem um pipeline próprio em cima do Express:

1. `cors`, `cookie-parser` e `express.json()` são aplicados globalmente.
2. Um middleware de autenticação tenta resolver o usuário por múltiplas fontes:
   - cookie `spark_edge_token`;
   - header `Authorization: Bearer ...`;
   - header `x-api-key`.
3. Um segundo middleware bloqueia rotas protegidas quando o usuário não está autenticado.
4. Os controllers são registrados dinamicamente a partir de metadata.
5. A resposta padrão passa por um wrapper que:
   - serializa sucesso em JSON;
   - mapeia erros para resposta padronizada;
   - trata erros de unicidade como mensagem amigável;
   - permite respostas especiais quando a rota usa templates ou precisa escrever diretamente no `Response`.

Implicação para o rewrite:

- o backend em Go deve ter middleware de autenticação global equivalente;
- deve existir um padrão de erro centralizado;
- a camada HTTP não deve depender de controllers “manuais” espalhados;
- alguns handlers precisam continuar podendo escrever diretamente a resposta;
- rotas que retornam conteúdo especial, stream ou arquivo precisam ser tratadas fora do fluxo JSON padrão.

## Como os controllers funcionam hoje

Os controllers são modularizados por decoradores:

- `@RestController('/base')` registra um controller sob um prefixo;
- `@RootLevelController()` permite registrar sem prefixo de `/api`;
- `@Get`, `@Post`, `@Put`, `@Patch`, `@Delete` definem o verbo HTTP;
- `@Middleware()` registra middlewares de controller;
- `@Body`, `@Query` e `@Param` injetam dados do request nos argumentos do handler;
- `usesTemplates` permite pular o wrapper padrão de resposta quando necessário;
- `skipAuth`, `allowSkipMFA` e `apiKeyAuth` existem como metadata de rota, mesmo quando parte da proteção ainda é aplicada em middleware global.

Como isso aparece no desenho da aplicação:

- os controllers são classes independentes e plugáveis;
- os services são injetados por construtor;
- a combinação de decoradores + container + registry funciona como um sistema de módulos;
- importar um controller já é suficiente para ele entrar no aplicativo.

Implicação para o rewrite:

- o Go precisa de um mecanismo equivalente de registro de rotas por módulo;
- o ideal é preservar a ideia de módulos plugáveis, mesmo sem copiar decorators;
- cada módulo deve declarar suas rotas, middlewares e dependências em um ponto único;
- o servidor principal deve apenas compor os módulos, não conhecer cada endpoint individualmente.

## Fluxo de módulos

O carregamento atual da aplicação depende de imports explícitos no bootstrap do servidor:

- controllers são importados para serem registrados;
- registries sincronizam dados com o banco antes do start;
- serviços globais são resolvidos via container;
- o ciclo de vida do Spark Cloud é disparado de forma assíncrona e não bloqueia o servidor HTTP.

Leitura prática:

- a aplicação é modular e extensível por registro, não por hardcode de rotas;
- a infraestrutura e os módulos de domínio se conectam por metadata e injeção;
- isso precisa ser refletido no projeto Go como composição explícita de módulos e registradores.

## Motor de execução de instâncias

Esta é uma das partes mais sensíveis da migração.

No código atual, o motor de execução é responsável por:

- localizar a instância e o script associados;
- validar se o script tem ambiente pronto;
- montar contexto de execução com dispositivo, instância, script, timestamp e trigger;
- resolver parâmetros usando templates e JSONPath;
- executar o script Python com timeout;
- capturar `stdout` e `stderr`;
- interpretar a saída como JSON quando possível;
- aplicar mapeamento, campos customizados e transformações;
- enviar os dados para os destinos configurados;
- enfileirar fallback quando o envio falha;
- registrar status, logs e histórico da execução;
- retornar a instância ao estado `idle` ao final do processo.

Subcomponentes que precisam ser migrados como unidades de comportamento:

- `InstanceRunnerService`: orquestra toda a execução;
- `PythonVenvService`: hoje cria e usa ambiente isolado por script, mas na versão Go isso deve ser substituído por uma integração compatível com `sparkit`;
- `TemplateResolver`: resolve expressões e paths dinâmicos no payload;
- `FallbackQueueService`: persiste e reprocessa payloads que falharam no destino;
- `DestinationFactory` e `BaseAdapter`: escolhem e executam o conector correto para cada destino;
- `script.helper`: prepara upload, inspeção, extração e inicialização do script.

Fluxo funcional que deve ser preservado no rewrite:

1. a instância dispara por gatilho manual, webhook ou intervalo;
2. o script é resolvido e validado;
3. `sparkit` é o formato padrão esperado para scripts instalados;
4. a entrada do script recebe um contrato de dados bem definido;
5. a saída do script é capturada e normalizada;
6. o payload é mapeado para cada destino configurado;
7. os adaptadores de destino fazem a entrega final;
8. falhas são registradas e podem cair em fallback local;
9. o histórico da execução é persistido com logs e status;
10. a instância volta para `idle` ao fim do processo.

Implicação para o Go:

- o motor de execução deve ser um pacote separado, não apenas um handler de controller;
- a captura de `stdout`, `stderr`, status de saída e timeout precisa ser tratada como API interna;
- o uso de `sparkit` precisa ser regra, não detalhe opcional;
- o motor precisa continuar sendo capaz de acionar destinos plugáveis;
- o fallback e o histórico de execução precisam sobreviver como partes de primeira classe.

## Inventário detalhado da superfície atual

### Backend principal

Prioridade P0:

- servidor REST e rotas;
- autenticação e sessão;
- acesso ao banco;
- entidades centrais de usuário, projeto, servidor, instância e credencial;
- scripts e execução local;
- integrações de fallback e persistência auxiliar.

Prioridade P1:

- jobs assíncronos;
- histórico de execuções;
- tags e relacionamentos secundários;
- dispositivos e recursos complementares;
- observabilidade e logs estruturados.

Prioridade P2:

- refinamentos de ergonomia da CLI;
- otimizações de consultas;
- conveniências do painel;
- migrações secundárias e utilitários administrativos.

### Core e runtime

Prioridade P0:

- cliente MQTT;
- publish/subscribe;
- reconexão;
- provisionamento;
- ciclo de vida da instância;
- estatísticas e estado do sistema.

Prioridade P0.1:

- motor de execução de instâncias;
- captura de entrada e saída de scripts;
- mapeamento de payload;
- fallback local;
- persistência do histórico de execução.

Prioridade P1:

- filas e retry;
- tratamento de falhas;
- cache local;
- sincronização com serviços externos.

### Banco de dados

Prioridade P0:

- schema base em SQLite;
- seeds essenciais;
- repositórios de entidades principais;
- integridade referencial;
- formatos de registro de execução e configuração.

Prioridade P1:

- repositórios secundários;
- consultas agregadas;
- migrações de compatibilidade.

### Frontend

Prioridade P0:

- reapontar client HTTP;
- autenticação;
- páginas de listagem e edição das entidades centrais;
- telas de instância, servidor, script e execução.

Prioridade P1:

- ajustes finos de contrato;
- mensagens de erro;
- feedback visual de operações assíncronas.

## Roadmap em ondas

### Onda 1: fundação

Entregas:

- projeto Go inicial;
- config;
- logger;
- health check;
- conectividade com banco;
- padrão de erro e resposta.

Objetivo:

- garantir que a nova base consegue subir sozinha e ser observada.

### Onda 2: domínio essencial

Entregas:

- usuários;
- projetos;
- servidores;
- credenciais;
- instâncias;
- tags;
- scripts;
- execuções.

Objetivo:

- recuperar o coração funcional da aplicação.

### Onda 3: runtime e integrações

Entregas:

- MQTT com EMQX;
- execução de Python com `sparkit`;
- motor de execução de instâncias;
- jobs assíncronos;
- fallback local;
- sincronização com serviços externos.

Objetivo:

- restabelecer o comportamento operacional da borda.

### Onda 4: API e frontend

Entregas:

- endpoints finais;
- adaptação do frontend;
- compatibilidade de contratos;
- validação manual dos principais fluxos.

Objetivo:

- permitir uso real da aplicação sobre o backend Go.

### Onda 5: corte

Entregas:

- remoção do TypeScript do backend;
- limpeza do monorepo;
- documentação final;
- atualização dos scripts de build e deploy.

Objetivo:

- consolidar o Go como implementação definitiva.

## Sequência recomendada de execução

### Fase 0: Inventário e congelamento de contrato

Objetivo:

- Mapear todos os endpoints existentes.
- Mapear comandos da CLI.
- Mapear entidades e tabelas.
- Mapear eventos MQTT e jobs.
- Mapear todas as entradas e saídas dos fluxos críticos.

Entregáveis:

- Catálogo de rotas.
- Catálogo de comandos.
- Catálogo de tabelas.
- Catálogo de eventos e tópicos.
- Lista de dependências externas.

Critério de saída:

- Todo comportamento relevante precisa estar documentado antes da primeira troca de implementação.

### Fase 1: Fundamentos do projeto Go

Objetivo:

- Criar a nova base do projeto Go.
- Definir tooling, estrutura de pastas, logging, config e validação.
- Padronizar erros e respostas.

Entregáveis:

- Estrutura inicial `cmd/`, `internal/` e `web/`.
- Sistema de configuração por ambiente.
- Logger.
- Helpers de erro e resposta.

Critério de saída:

- O projeto Go sobe, lê configuração e responde health checks.

### Fase 2: Banco de dados

Objetivo:

- Recriar o schema em Go.
- Recriar migrações e seeds.
- Reimplementar os repositórios do domínio.

Entregáveis:

- Conexão com o banco.
- Migrações reproduzíveis.
- Seeds idempotentes.
- Repositórios com testes.

Critério de saída:

- É possível persistir e consultar entidades centrais com o mesmo comportamento esperado do backend antigo.

### Fase 3: Core do domínio

Objetivo:

- Reescrever o núcleo de regras de negócio.

Submódulos:

- instâncias
- servidores
- credenciais
- projetos
- tags
- execuções
- fallback
- mapas de dados

Critério de saída:

- Os casos de uso centrais funcionam sem depender do TypeScript antigo.

### Fase 4: Infraestrutura de execução

Objetivo:

- Reimplementar as integrações técnicas.

Submódulos:

- MQTT.
- execução de scripts Python.
- agendamento.
- filas e retry.
- importação/exportação de arquivos.

Critério de saída:

- O runtime executa tarefas locais e eventos assíncronos com controle de timeout, logs e falhas previsíveis.

### Fase 5: API REST

Objetivo:

- Recriar a superfície HTTP que o frontend consome.

Submódulos:

- auth.
- users.
- projects.
- servers.
- credentials.
- instances.
- scripts.
- executions.
- system/status.

Critério de saída:

- O frontend consegue operar sem depender das implementações antigas.

### Fase 6: CLI

Objetivo:

- Reescrever os comandos locais e administrativos.

Submódulos:

- connect.
- disconnect.
- pair.
- provision.
- reconnect.
- remove.
- status.
- validações e diagnósticos.

Critério de saída:

- Operações locais e administrativas funcionam fora do runtime TypeScript.

### Fase 7: Frontend

Objetivo:

- Manter o Vite, mas apontar para a nova API Go.

Atividades:

- Ajustar base URL.
- Rever clientes HTTP.
- Validar formulários, fluxos de autenticação e telas de listagem/edição.
- Corrigir diferenças de contrato.

Critério de saída:

- O frontend opera integralmente sobre o backend novo.

### Fase 8: Operação paralela

Objetivo:

- Rodar antigo e novo lado a lado por um período.

Atividades:

- Comparar respostas.
- Validar migração de dados.
- Monitorar logs e métricas.
- Corrigir divergências.

Critério de saída:

- O novo backend se comporta como substituto confiável do legado.

### Fase 9: Corte e limpeza

Objetivo:

- Remover dependências antigas.
- Simplificar scripts e pipelines.
- Desativar o backend TypeScript.

Entregáveis:

- Documentação atualizada.
- Scripts de build simplificados.
- Estrutura final do repositório.

Critério de saída:

- O projeto passa a ser mantido em Go como fonte de verdade do backend.

## Ordem de prioridade técnica

1. Banco de dados e contratos de persistência.
2. Casos de uso centrais do domínio.
3. Execução de Python e jobs assíncronos.
4. MQTT e integrações de borda.
5. API REST.
6. CLI.
7. Ajustes no frontend.
8. Corte do TypeScript.

## Riscos principais

- Recriar comportamento implícito do backend antigo sem testes de regressão.
- Diferenças de serialização entre TypeScript e Go.
- Execução insegura ou instável de scripts Python.
- Sincronização frágil com MQTT e filas.
- Divergência entre o que o frontend espera e o que a nova API entrega.

## Estratégia de mitigação

- Criar testes de contrato antes da migração funcional.
- Preferir implementação por casos de uso, não por tradução de controllers.
- Isolar scripts Python com timeout, logs e cancelamento.
- Definir tipos e erros consistentes desde o início.
- Manter o frontend como consumidor estável enquanto o backend muda por baixo.

## Critérios de sucesso do projeto

- O frontend atual continua utilizável.
- As entidades principais persistem e são consultáveis.
- A CLI continua suportando as operações essenciais.
- O runtime de instâncias executa scripts Python corretamente.
- O MQTT funciona com reconexão e publicação/subscrição confiáveis.
- O repositório pode abandonar o backend TypeScript sem perda funcional relevante.

## Próximo passo recomendado

Abrir uma segunda etapa de detalhamento com:

- lista completa de endpoints atuais;
- lista completa de tabelas e relações;
- lista completa dos comandos da CLI;
- desenho da estrutura final dos pacotes Go;
- backlog priorizado por sprint.
