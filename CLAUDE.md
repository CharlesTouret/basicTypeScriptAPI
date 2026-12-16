# basicTypeScriptAPI
Modèle de départ d'une API REST en TypeScript (Express, Supabase, Drizzle, Zod), base du back de mon outil de prospection. Le front qui l'appelle est `CharlesTouret/basicReact`.

Ce fichier dit comment écrire du code dans ce dépôt. Les commandes, les environnements et les tests sont dans son « Profil de code », hors de ce dépôt ; s'il n'est pas chargé, les scripts de `package.json` font foi.

## Architecture
- `src/index.ts` : l'app Express, le rate limit, Swagger sur `/api-docs`, le branchement des routeurs et le handler d'erreurs global.
- `src/routes/` : un routeur par domaine (`auth.ts`, `user.ts`), qui ne fait que le HTTP : validation, auth, appel au controller, code de réponse.
- `src/routes/middlewares/` : `auth.ts` et `validators.ts`.
- `src/routes/validationSchemas/` : les schémas Zod d'entrée et de sortie, un fichier par domaine.
- `src/controllers/` : la logique métier, sans `req` ni `res` ; il reçoit des valeurs typées et lève une `Error` avec un code de `src/utils/constants.ts`.
- `src/controllers/clients/` : les clients externes (`db.ts` pour Drizzle sur Postgres, `supabase.ts`, `sentry.ts`).
- `src/utils/` : `constants.ts` (variables d'environnement chargées dans `env`, codes d'erreur), `helpers.ts`, `swagger.json`.
- `src/types/` : les types tirés du schéma de base.

## Librairies
| Besoin | Librairie | À ne pas utiliser à la place |
| --- | --- | --- |
| Framework HTTP | Express 4 (+ `cors`, `body-parser`, `express-rate-limit`) | un autre framework |
| Validation | Zod (`validateSchema`) | une validation à la main dans le handler |
| Base de données | Drizzle ORM sur `postgres` | du SQL en chaîne, Knex pour les requêtes |
| Migrations | Knex (`database/migrations/`) | une modification dans l'interface de Supabase |
| Auth et fichiers | Supabase (`@supabase/supabase-js`) + `jsonwebtoken` | |
| Erreurs | Sentry (`@sentry/node`) en staging et production | |
| Dates | dayjs | moment, `Date` à la main |
| Appels HTTP sortants | axios | |
| Doc de l'API | `swagger-ui-express` + `src/utils/swagger.json` | |
| Tests | Jest + ts-jest | |
| Lint et format | ESLint + Prettier | |

## Créer une route
1. Écrire le schéma Zod dans `src/routes/validationSchemas/<domaine>.ts`, sous la forme `z.object({ body, query, params })` (seulement les parties utilisées), et le type de sortie avec `z.infer`.
2. Ajouter le handler dans `src/routes/<domaine>.ts` : `router.<méthode>('<chemin>', [auth(false), validateSchema(<schéma>)], async (req: AuthRequest, res, next) => { … })`.
3. Mettre la logique dans `src/controllers/<domaine>.ts`, exportée dans l'objet par défaut du fichier.
4. Dans le handler : `try` sur l'appel au controller, `res.status(200).send(...)` ; dans le `catch`, traduire chaque code d'erreur connu en code HTTP (`404` pour `NOT_FOUND`…), sinon `next(err)` pour le handler global (500 et Sentry).
5. Pour un nouveau domaine, brancher le routeur dans `src/index.ts` : `app.use('/<domaine>', apiLimiter, <Router>)`.
6. Ajouter la route à `src/utils/swagger.json` et un test dans `src/__tests__/controllers/<domaine>.ts`.

Exemple : `src/routes/auth.ts` (route publique). `src/routes/user.ts` n'est pas encore un bon modèle (voir « À ne pas faire »).

## Middlewares
| Middleware | Fichier | Ce qu'il fait | Quand l'utiliser |
| --- | --- | --- | --- |
| `auth(bypassAuth)` | `src/routes/middlewares/auth.ts` | Lit `Authorization: Bearer <jeton>`, vérifie le JWT et met son contenu dans `req.user` ; sans jeton valide, répond 401, sauf si `bypassAuth` est `true` | `auth(false)` sur chaque route connectée ; `auth(true)` pour une route publique qui veut connaître l'utilisateur s'il l'est |
| `validateSchema(schema)` | `src/routes/middlewares/validators.ts` | Valide `body`, `query` et `params` (décodés) avec le schéma Zod ; 400 avec l'erreur Zod sinon | Sur chaque route qui reçoit une entrée |
| `apiLimiter` | `src/index.ts` | 4000 requêtes par IP toutes les 5 minutes | Sur chaque routeur, au branchement |

## Authentification
- La connexion passe par `POST /auth/signin` : Supabase vérifie l'email et le mot de passe (`controllers/auth.ts`), puis l'API signe son propre JWT (HS256, `{ userId }`, durée `JWT_EXPIRE_TIME`) avec `SECRET_JWT_KEY`.
- Le front envoie ce jeton dans `Authorization: Bearer <jeton>` ; `auth()` le vérifie et met `{ userId }` dans `req.user`.
- Une route qui lit ou change les données d'un utilisateur vérifie que `req.user.userId` y a droit ; `auth()` ne le fait pas.
- Secrets : `SECRET_JWT_KEY`, `SUPABASE_KEY`, `DATA_BASE_URL`, dans `.env` (jamais commité).

## Base de données
- Drizzle sur Postgres (Supabase) pour les requêtes, Knex pour les migrations (`database/migrations/`).
- Un changement de schéma passe par une migration Knex (`up` et `down`), jamais par l'interface de Supabase ; puis les types Drizzle se régénèrent (`pullModel`). Le README donne les étapes.

## Erreurs et logs
- Un controller lève `new Error(<CODE>)` avec un code de `src/utils/constants.ts` ; le handler le traduit en code HTTP.
- Ce qui n'est pas traduit part dans `next(err)` : le handler global répond 500 `INTERNAL_SERVER_ERROR`, et Sentry le suit en staging et en production.

## À ne pas faire
- `loadEnvVariablesInConst` (`src/utils/helpers.ts`) ne charge aujourd'hui que deux variables : une nouvelle variable d'environnement s'y ajoute, sinon `env.<nom>` est `undefined`.
- Les controllers `user.ts` rendent encore des données simulées : ne pas les prendre pour un vrai accès à la base.
- `src/routes/user.ts` appelle `auth()` sans argument, garde des `@ts-ignore`, et son schéma attend `params.id` en nombre alors que la route est `/:userId` en chaîne : elle répond 400 à chaque appel. À corriger avant de s'en inspirer.
- Le dépôt est public : aucune donnée perso dans le code ni les tests, seulement des valeurs factices.
