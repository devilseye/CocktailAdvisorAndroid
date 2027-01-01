# Cocktail Advisor — Android agent rules

Canonical project documentation: [backend docs](https://github.com/devilseye/CocktailAdvisorBackend/tree/develop/docs) (merge matching documentation PR first). [Local guide](docs/README.md).

Android is post-MVP: do not implement new features until the web MVP and Android stage are approved. Preserve the existing Kotlin/MVVM/Flow/Room foundation unless a migration is justified and reviewed. Confirm compatible JDK/SDK/Gradle/Kotlin/AndroidX versions with reproducible local build. API and authentication follow shared REST/OpenAPI and Keycloak contract; Android has its own OIDC public client with PKCE, secure platform token storage. Local cache must not expose another user's private data, should respect server visibility and account switching. No unsupported offline writes or sync conflict rules without agreement.

Separate branch/PR for each approved stage; local lint/unit/instrumented/build checks where possible, test actual API and device/emulator, independent QA/review and release gate. Do not use real customer data or secrets in Git. Scope and exact SHA explicit, owner merges PRs. Report actual errors and unverified scenarios, avoid unnecessary CI and extra QA branches.
