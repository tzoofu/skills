# Stack-Specific Checks

Read-only scan. Run only the sections whose stack you detect (build files, imports). Report
`file:line | what goes wrong | proposed fix`; every finding goes through the usual verify step.

## Kotlin and Jetpack Compose

- **Recomposition**: unstable parameters (`List`, mutable classes) on hot composables; lambdas or objects created in the body without `remember`; missing `key` in `LazyColumn`/`LazyRow` items; state read too high in the tree.
- **State**: `collectAsState` where `collectAsStateWithLifecycle` fits; `remember` for state that must survive rotation (`rememberSaveable`); side effects in the body instead of `LaunchedEffect`/`DisposableEffect` with correct keys.
- **Coroutines and lifecycle**: `GlobalScope`; collecting flows without lifecycle; leaked contexts or Views held in ViewModels; blocking calls on `Dispatchers.Main`; unhandled exceptions in launched jobs.
- **Data**: Room/Firestore calls on the main thread; unbounded listeners never removed; paging missing on large lists.
- **Security**: secrets or `google-services` keys beyond what's meant to be public; `android:exported` components without need; cleartext traffic; WebView with JS and untrusted URLs; weak backup rules.
- **RTL**: see `references/rtl-a11y.md`.

## Firebase and Firestore

- Rules: no `allow read, write: if true` or `if request.auth != null` as the only guard on user data; ownership checked (`request.auth.uid == resource.data.userId`); writes validate field names, types and sizes; admin-only fields not writable by clients.
- Authorization lives in rules or server code, never only in the client.
- Queries match indexes and are bounded (`limit`); listeners are detached; no reads of whole collections to filter client-side.
- Admin SDK keys or service-account JSON never reach the client bundle or git.
- Storage rules limit type, size and path ownership.

## Next.js and Vercel

- `NEXT_PUBLIC_*` variables never hold secrets; server-only code (DB, admin SDK, API keys) isn't imported by client components.
- Route handlers and server actions check auth and validate input on every call.
- Prices, totals and roles are recomputed server-side.
- Caching: user-specific responses aren't cached publicly; `fetch`/route cache settings match the data's freshness.
- Preview deployments don't use production credentials.
