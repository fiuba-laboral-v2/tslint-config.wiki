1) Las carpetas y archivos que refieren a entidades (en singular) como `Database`, `Environment`, `Admin`, `Logger` van en mayúscula. Exceptuamos los archivos que exportan una instancia de una clase (por ejemplo, `export apolloClient = new ApolloClient` va a resultar en `apolloClient.ts`)

2) Las carpetas y archivos que actúan como contenedores (en general, en plural) como `graphql`, `config`, `models`, `migrations`, `defaultTranslations`, `queries`, `fieldTypes` van en minúscula. También los "sustantivos comunes", como `compontent` y `container` dentro de `NavBar`.

3) Si hay un default export nombrado, llamarlo igual que al archivo (ejemplo: `export default Database` en `Database.ts`)

4) La estructura de carpetas de `/test` tiene que imitar la estructura de `/src`.
(Se puede mapear un archivo a una carpeta, para tener multiples archivos de test para un solo archivo en `src`: por ejemplo `src/graphql/Admin/queries.ts` mapea a `test/graphql/Admin/queries/getAdminById.test.ts`, es decir, hay múltiples archivos `.test.ts` para testear un único `.ts`)

5) Intentar no anidar en los tests (`describe { describe { test } }`) sino más bien dividir los tests en distintos archivos en cuanto surja esa necesidad, al estilo de lo mencionado en el punto 4.