# Backend

GraphQL API for the chat app: Node.js, TypeScript (ESM), Express, Apollo Server 4, TypeGraphQL, Prisma on **MySQL**, Redis, BullMQ, Inversify.

## Commands

| Task | Command |
|---|---|
| Dev server (watch) | `npm run dev`, which serves `http://localhost:9000/graphql` |
| Tests | `npm test` (Jest + ts-jest; coverage is always collected) |
| Single test | `npx jest path/to/file.test.ts` |
| Type check | `npx tsc --noEmit -p tsconfig.json` |
| New migration | `npm run migrate:dev -- --name <snake_case_name>` |
| Regenerate typed SQL | `npm run sql-generate` |
| Build | `npm run build` (`tsc` + `tsc-alias`) |

There is no lint script or ESLint config. The dev server needs MySQL and Redis running locally. Config comes from `.env`; see `src/config/development.ts` for the keys.

## Architecture (clean architecture)

```
src/
  domain/          entities, enums, value objects, repository interfaces, event/queue/cache ports, domain DTOs
  application/     use cases (one folder each), use-case DTO mappers, app utils
  infrastructure/  Prisma repos + mappers, Redis, BullMQ producer/worker, Redis pub/sub, cron schedulers, Google OAuth, DI
  interfaces/      GraphQL resolvers, GraphQL DTOs (@ObjectType), input types (@InputType), GraphQL mappers
  shared/          constants, logger (Winston), isAuth middleware, response helpers, utils
  index.ts         Express + Apollo + graphql-ws bootstrap
```

Dependencies point inward: `domain` imports nothing from the other layers, and `application` depends on `domain` interfaces, not on Prisma or Redis directly. Use the aliases `@domain/*`, `@application/*`, `@infrastructure/*`, `@interfaces/*`, `@shared/*` and `@config/*`. If you add an alias, update both `tsconfig.json` (`paths`) and `jest.config.ts` (`moduleNameMapper`).

### Adding a use case

Follow an existing example such as `application/usecases/message/get-message-by-id/`:

1. Create `application/usecases/<domain>/<verb-noun>/` with five files:
   - `<name>.usecase.ts`: `export interface I<Name>UseCase { execute(req): Promise<Res> }`
   - `<name>.request.ts`: the request type
   - `<name>.response.ts`: `UseCaseResponse<T>` from `@shared/responses`
   - `<name>.impl.ts`: an `@injectable()` class whose dependencies come in through `@inject(TYPES.X)`
   - `index.ts`: re-exports all four
2. Re-export it from the domain folder's `index.ts`.
3. Add a symbol to `infrastructure/external/di/inversify/types.ts` and a binding in `inversify.config.ts`.
4. Call it from a resolver through `container.get<IXUseCase>(TYPES.X)` in the resolver constructor, which is the existing convention.
5. Add `<name>.impl.test.ts` next to the implementation. Construct the class directly with `jest.fn()` mocks; no DI container is needed.

### Resolver tests

Resolver tests don't sit next to the resolvers. Put them in `interfaces/graphql/resolvers/__tests__/<ResolverName>/`, one file per area, named `<ResolverName>.<area>.test.ts` (for example `__tests__/UserResolver/UserResolver.presence.test.ts`). Import the resolver with `../../<ResolverName>`. Resolvers build their dependencies from the container, so mock `@infrastructure/external/di/inversify/inversify.config` the way the existing files do.

### Error and response contract

- Repositories return `RepositoryResponse<T, Error>`, shaped `{ value, error? }`.
- Use cases return `UseCaseResponse<T>`, shaped `{ data, error?: string }`. Catch errors and return them; don't throw.
- Resolvers return a `GlobalResponse(T)` subclass, shaped `{ statusCode, message, data, error }`, declared as `@ObjectType() class XResponse extends GlobalResponse(XDTO) {}`. Report errors through the `error` field with an `http-status-codes` status. Don't throw GraphQL errors (the exception is `isAuth`, which throws).
- Log through the injected `ILogger` (`TYPES.WinstonLogger`), not `console`.

### Data mapping

- Prisma model, domain entity, use-case DTO and GraphQL DTO are separate types. Convert between them with the existing mappers: `infrastructure/persistence/mappers`, `application/usecases/dtos`, `interfaces/graphql/mappers`. Don't return Prisma objects from use cases.
- Domain entities are classes with private fields and getters/setters. Factory logic such as sanitization lives in static `create()` (see `domain/entities/Message.ts`).

## Database (Prisma + MySQL)

- Schema: `src/infrastructure/persistence/databases/mysql/prisma/schema.prisma` (path set in `package.json`).
- Every schema change needs a migration created with `migrate:dev`. Never edit applied migrations.
- Use camelCase fields with `@map("snake_case")` columns, UUID string ids, and `createdAt`/`updatedAt` mapped to `created_at`/`updated_at`.
- Raw SQL goes in `prisma/sql/*.sql` (Prisma `typedSql`) and must be **MySQL** syntax. Run `sql-generate` after editing it.
- Conversations are paginated with cursors over `(lastMessageAt, id)`. Reuse `CursorBasedPaginationParams` and `CursorBasedPaginationDTO`.

## Auth and authorization

- Session-based. On login the resolver sets `req.session.userId`. Context is `{ req, res }` (see `src/types.ts`).
- Protect resolvers with `@UseMiddleware(isAuth)`. This is the preferred style for new code; some older resolvers check `userId` inline instead.
- **Always take the acting user from `ctx.req.session.userId`, never from a GraphQL argument.**
- **For anything scoped to a conversation, check in the use case that the user is a participant.** `CreateMessageUseCase` has an example of this check.
- If you find existing code that breaks these rules, don't copy it; tell the user. This repo is public, so don't describe open weaknesses in tracked files, issues or PRs.

## Real-time and background work

- **Pub/sub:** `infrastructure/persistence/websocket/redis-pubsub/`. Topics are in `topics.ts` and payload types in `types.ts` (`PubSubProps`). Publish through `IMessageEventPublisher` (`TYPES.MessagePublisher`), not `pubSub` directly.
- **Subscriptions:** declared in resolvers with `@Subscription({ topics, filter })`. Without a `filter`, an event goes to every client. For anything tied to a conversation, put `recipientUserIds` in the payload and use `filter: isRecipient` (`interfaces/graphql/subscriptionFilters`), as `newMessageAdded` does.
- **Message creation is synchronous:** the `createMessage` mutation runs `CreateMessageUseCase` directly. It saves the message in one transaction (`ITransactionManager`; the first message to one user also locks the user pair and creates or reuses the 1:1 conversation), then publishes `NEW_MESSAGE_SENT` after the commit.
- **BullMQ** (`MessageQueueProducer` → `MessageQueueWorker`) handles the participant read-state jobs (`message-seen-update`, `batch-update-last-received-message`). New job types need both a producer method and a worker branch.
- **Transactions:** `ConversationPrismaRepository`, `MessagePrismaRepository` and `UserPrismaRepository` read their client from `PrismaClientProvider.client`, which is the open transaction inside `ITransactionManager.run` and the root client otherwise. The other repositories still inject `TYPES.PrismaClient`, so their calls do **not** join `run`; switch a repository to the provider before using it inside a transaction. Inside `run`, signal a failure by throwing `TransactionAbortError` so the transaction rolls back.
- **Cron jobs:** `infrastructure/persistence/scheduler/`, registered in `setupAllSchedulers()`.
- **Presence:** Redis hashes with the key `user-presence:<userId>` and TTL `PRESENCE_TTL_SECONDS`. Build the key with `userPresenceKey(userId)`, and match it with `USER_PRESENCE_KEY_PREFIX` (both in `@shared/constants`); never write the string by hand. The heartbeat, offline threshold, cleanup job and TTL timings are constants in `shared/constants/cache.ts` and must keep the relationship documented there. How it works end to end: `src/documentation/presence-tracking.md`.

## Conventions

- Double quotes and semicolons; match the surrounding file.
- Folders are kebab-case in `usecases/` and camelCase or PascalCase elsewhere. Classes are PascalCase, and interfaces are prefixed with `I`.
- `tsconfig` is **not** `strict`, and older code relies on implicit `any` (for example `catch (error) { error.message }`). Type new code explicitly.
- "Presense" (misspelled) appears in many existing identifiers. Keep the existing names when editing those files, and use "presence" in new names.
- `Post`, `interfaces/controllers/` and `PostPrismaRepository` are legacy from the template. Don't build on them.
- `dist/`, `coverage/` and `logs/` are generated. Don't edit them.
