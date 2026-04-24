# java-vue-task-board

Sistema **Kanban** simples para gestão de tarefas, com colunas **To Do**, **Doing** e **Done** e reordenação por **drag and drop**. Backend em **Java Spring Boot** expondo uma **API REST** com **DDD leve + Service Layer**, consumido por um frontend **Vue 3** com **Composition API** e **Pinia**.

## Objetivo

Resolver a gestão pessoal/de equipes pequenas de tarefas em formato Kanban: cada usuário organiza seus quadros, move cartões entre colunas (To Do / Doing / Done), define prioridade e prazo, e acompanha o andamento visualmente. O foco é substituir planilhas e post-its por um fluxo leve, com autenticação, isolamento por usuário e UX de drag and drop.

## Stack

- **Backend:** Java 21, Spring Boot 3.x (Web, Data JPA, Validation, Security + JWT), MapStruct, Lombok, Flyway
- **Frontend:** Vue 3 (Composition API, `<script setup>`), TypeScript strict, Vite, Pinia, Vue Router 4, Axios, vuedraggable, VeeValidate + Zod
- **Banco:** MySQL ou PostgreSQL (provider selecionável); H2 em dev opcional
- **Cloud:** Docker / docker-compose para ambiente local; preparado para deploy em qualquer runtime de container (Fly.io, Render, AWS ECS, Railway)
- **Testes:** JUnit 5, Mockito, AssertJ, Testcontainers, RestAssured (backend); Vitest + Vue Test Utils (frontend)

## Arquitetura

- **DDD leve** — agregado é `Board`; `BoardColumn` e `Task` pertencem a ele. Alterações passam por comportamento de domínio (`board.moveTask(...)`, `task.changePriority(...)`), evitando _anemic domain model_.
- **Service Layer** — controller fino → service orquestra regras → repository Spring Data JPA → domain.
- **SOLID** — separação clara entre Controller, Service, Repository, Domain e Mapper (MapStruct); DTOs de entrada/saída isolam a camada HTTP do domínio.
- **REST** — recursos versionados sob `/api`, envelope `{ data, success }` e `@RestControllerAdvice` padronizando erros.
- **CQRS / Clean Architecture** — não aplicados (escopo não justifica); priorizou-se simplicidade sobre formalismo.

## Funcionalidades

- **Cadastro** — registro de usuário, criação de boards, colunas e tarefas
- **Edição** — título, descrição, prioridade (`low`/`medium`/`high`) e `dueDate` da tarefa; renomear boards e colunas
- **Exclusão** — boards, colunas (bloqueado se houver tarefas) e tarefas
- **Listagem** — boards do usuário autenticado e tarefas por coluna
- **Filtros** — por prioridade e prazo na view do board
- **Autenticação** — JWT Bearer em todos os endpoints, exceto `/api/auth/register` e `/api/auth/login`; isolamento por usuário em toda query
- **Drag and drop** — reordenar tarefas dentro de uma coluna e mover entre colunas com atualização otimista

## Como executar

```bash
# Sobe banco + api + front
docker-compose up -d
```

Endpoints ao subir:

- Frontend: http://localhost:5173
- API: http://localhost:8080
- Swagger UI: http://localhost:8080/swagger-ui.html
- Health: http://localhost:8080/actuator/health

Execução manual (desenvolvimento):

```bash
# Backend
cd api && ./mvnw spring-boot:run

# Frontend
cd front && npm install && npm run dev
```

Variáveis em `front/.env` (`VITE_API_URL`) e perfis Spring em `application-{dev,prod}.yml` (`DB_URL`, `DB_USER`, `DB_PASSWORD`, `JWT_SECRET`). Flyway roda automaticamente no boot.

## Prints

_Adicionar imagens das telas._

- `docs/prints/login.png` — tela de login
- `docs/prints/board.png` — board Kanban com as três colunas
- `docs/prints/task-dialog.png` — criação/edição de tarefa
- `docs/prints/drag-and-drop.gif` — movimentação entre colunas

## Aprendizados demonstrados

O projeto prova, tecnicamente:

- **Spring Boot 3 end-to-end** — Web, Data JPA, Validation (Jakarta Bean Validation), Security com filtro JWT, Actuator.
- **Spring Data JPA** — repositórios tipados, `@Query` JPQL para leituras customizadas, transações em mutações, Flyway para versionamento de schema.
- **DTOs e MapStruct** — isolamento entre domínio e HTTP, mapeamento gerado em compile time (tipado e sem boilerplate).
- **Services e Controllers** — regra no service, controller apenas orquestra request/response; `@Transactional` delimita unidades de trabalho.
- **Validation + tratamento de erros** — Bean Validation nos DTOs, `@RestControllerAdvice` global com envelope padronizado e mapeamento consistente de exceção → HTTP code.
- **DDD leve** — agregado `Board` protege invariantes (posição única por coluna, recalculo estável ao mover); comportamento na entidade, não em setters.
- **Vue 3 Composition API + `<script setup>` + TypeScript strict** — componentes coesos, inferência de tipos confiável, menos boilerplate que Options API.
- **Pinia** — stores tipadas, actions assíncronas, composição com composables (`useAuth`, `useToast`).
- **Drag and drop com update otimista** — `vuedraggable` (SortableJS) calcula `{ columnId, position }`, store aplica local e chama `PATCH /api/tasks/{id}/move`; em falha, reverte e dispara toast.
- **Testes em camadas** — unit (Mockito/Vitest), integração com Testcontainers subindo banco real, `@WebMvcTest` para a camada web.
