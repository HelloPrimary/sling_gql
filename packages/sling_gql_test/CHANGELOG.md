## 1.2.3

 - Update a dependency to the latest release.

## 1.2.2

 - **FIX**(sling_gql): repair pubspec metadata after repository move. ([9965e67a](https://github.com/helloprimary/sling_gql/commit/9965e67a9476989e2f5b9dc958a77ef12644adf3))
 - **FIX**(sling_gql): move repository to helloprimary/sling_gql. ([2175b5b9](https://github.com/helloprimary/sling_gql/commit/2175b5b9005ca35073c18f8701ee82508bb05272))

## 1.2.1

 - Update a dependency to the latest release.

## 1.2.0

 - **FEAT**(sling_gql_test): __typename is inferred at the root of mutations and subscriptions. ([fafb9b1c](https://github.com/tpucci/sling_gql/commit/fafb9b1ca9d4d98ce896b20bec450d3af36f4ba5))
 - **FEAT**(sling_gql_test): MockGraphQLServer(schema:) infers the __typename of object types. ([a95a320d](https://github.com/tpucci/sling_gql/commit/a95a320dbb1d4d174436e0cf542fb8ecf3e2ce7c))

## 1.1.1

 - **FIX**(sling_gql_test): a nullable key field the data leaves out gets the object's path. ([1d49b0f5](https://github.com/tpucci/sling_gql/commit/1d49b0f5c19125313361871910fc95c2354cbc9d))

## 1.1.0

 - **FEAT**(sling_gql_test): MockGraphQLServer(schema:) fills the fields a test leaves out. ([5974b663](https://github.com/tpucci/sling_gql/commit/5974b66337ae773dc68a2f1c0b986c2b6a31f4c5))

## 1.0.2

 - Update a dependency to the latest release.

## 1.0.1

 - Update a dependency to the latest release.

## 1.0.0

> Note: This release has breaking changes.

 - First stable release. Upgrading from 0.x: see [Upgrading to 1.0](https://tpucci.github.io/sling_gql/guides/upgrading-to-1-0/).

 - **FEAT**(sling_gql_test): MockGraphQLServer.failNext, request headers, GraphQLError(code:). ([98fa786a](https://github.com/tpucci/sling_gql/commit/98fa786a394491d5c2eae25e4a5f5ce1a546ea85))
 - **DOCS**(repo): Versioning sections in the adapter, test and generator READMEs ([#73](https://github.com/tpucci/sling_gql/issues/73)). ([a3574704](https://github.com/tpucci/sling_gql/commit/a35747046d8fa901476b73825661861c9acf78ce))
 - **BREAKING** **REFACTOR**(sling_gql_test): rename GraphQLError to MockGraphQLError ([#73](https://github.com/tpucci/sling_gql/issues/73)). ([b144a1d8](https://github.com/tpucci/sling_gql/commit/b144a1d88bd38ce1105cfccaac50622777b3f4fd))
 - **BREAKING** **REFACTOR**(sling_gql): settle the 1.0 public surface ([#73](https://github.com/tpucci/sling_gql/issues/73)). ([0f1e6992](https://github.com/tpucci/sling_gql/commit/0f1e6992e8cb3caee34071000742b2e10ddae482))

## 0.1.1+2

 - Update a dependency to the latest release.

## 0.1.1+1

 - Update a dependency to the latest release.

## 0.1.1

 - **FEAT**(sling_gql_test): inline fragments in MockGraphQLServer. ([5009ade1](https://github.com/tpucci/sling_gql/commit/5009ade15e943755d0e427e547cd43242a900df5))
 - **FEAT**(sling_gql_test): MockGraphQLServer(subscription:) with Stream fields. ([09ba6e76](https://github.com/tpucci/sling_gql/commit/09ba6e763258e5367068dc3d230beb91de7029c6))
 - **FEAT**(sling_gql_test): test helpers package ([#16](https://github.com/tpucci/sling_gql/issues/16)). ([ff3dd319](https://github.com/tpucci/sling_gql/commit/ff3dd319b823de7df120f1821ad99ade2faf80d6))

## 0.1.0

Initial release.

- `MockGraphQLServer`: in-memory server resolving the client's documents against plain Dart data / resolvers; `GraphQLError`, request log, `latency`.
- `pumpUntilSettled` / `tester.pumpUntilSettled(client)` on top of `SlingClient.isIdle` / `whenIdle`.
- `useRealNetwork()`, `disposeAfterTest()`.
