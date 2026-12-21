# Revue dépendances — 2026-12-21

**Date de rédaction** : 2026-12-21
**Réviseur** : Pierre-Eric Tessa
**Revue précédente** : [deps-review-2026-10-10.md](./deps-review-2026-10-10.md)
**Prochaine revue prévue** : 2027-01-21

Événement déclencheur : le job planifié de `deps-audit.yml` échoue sur `main` chaque
lundi depuis le 2026-10-19 (`dotnet-audit`) et le 2026-10-26 (`npm-audit`), et la revue
précédente avait fixé son réexamen au 2026-11-09. Période couverte : du 2026-10-10 au
2026-12-21, sur `main` au commit 3398277 (fusion de la PR #44).

---

## 1. Résumé

- CVE corrigées depuis la dernière revue : 34 avis, 5 NuGet et 29 npm (§2), par la PR qui ajoute cette revue ; et deux outils .NET locaux qui embarquaient des bibliothèques vulnérables (§2, « Outils .NET locaux »)
- Avis suivi par la revue précédente : braces (GHSA-vfj7-8cjw-p6xm), retiré de la GitHub Advisory Database le 2026-10-23 (§2)
- Exceptions actives (voir tableau §3) : 0
- Dépendances ≥ 2 versions majeures de retard : 1, `@types/node`, volontairement (§4)
- État `deps-audit.yml` depuis la dernière revue : 12 vert / 51 rouge, en ne comptant que les runs où les audits ont tourné (runs #28 à #109 ; 19 runs sans manifeste modifié n'ont rien audité)

## 2. CVE corrigées depuis la dernière revue

Toutes corrigées le 2026-12-21, dans la PR qui ajoute cette revue. Côté npm, les
versions retenues ont été publiées avant le 2026-12-14 (`npm audit fix --before`),
pour garder le délai de 7 jours de `dependabot.yml`.

| Package | Version avant → après | Sévérité | CVE / advisory | Date correction | Écosystème |
|---|---|---|---|---|---|
| Microsoft.Extensions.Identity.Core (transitive, projet UnitTests ; ailleurs fourni par le framework ASP.NET Core) | 10.0.12 → 10.0.16 | High, Moderate | GHSA-fq9x-gv3c-8fxr (High) ; GHSA-47j5-f64q-w7xc (Moderate) | 2026-12-21 | nuget |
| Microsoft.AspNetCore.Identity.EntityFrameworkCore | 10.0.12 → 10.0.16 | Moderate | GHSA-47j5-f64q-w7xc | 2026-12-21 | nuget |
| Microsoft.Bcl.Cryptography (transitive, via Microsoft.IdentityModel.Tokens 8.19.2) | 10.0.2 → 10.0.16 (version imposée) | High | GHSA-jhxf-6qff-p2jg | 2026-12-21 | nuget |
| System.Security.Cryptography.Pkcs (transitive, via MimeKit 4.18.1) | 10.0.0 → 10.0.16 (version imposée) | High, Moderate | GHSA-846f-f764-76mx (High) ; GHSA-2fmv-rv2c-59x7 (Moderate) | 2026-12-21 | nuget |
| zod | 4.6.5 → 4.6.7 | High | GHSA-mrhx-c7xc-m3w5 | 2026-12-21 | npm, production |
| vite | 8.3.0 → 8.3.8 | Critical (1), High (1), Moderate (4), Low (1) | GHSA-p4f5-76q4-ffq7 (Critical) ; GHSA-587h-7wmj-h5pm (High) ; GHSA-698v-4r3x-3vcv, GHSA-r825-w8mm-5pxw, GHSA-rq7h-c2jc-7f22, GHSA-vfpm-58rq-9qcg (Moderate) ; GHSA-9jrq-w75r-8gcw (Low) | 2026-12-21 | npm, dev |
| cross-spawn | 7.0.6 → 7.1.2 (`overrides` pour `@hey-api/shared` 0.5.0) | Critical (1), High (2) | GHSA-ghv9-86vm-4v8m (Critical) ; GHSA-w3gc-668g-rf8f, GHSA-m6qr-m48x-3xhh (High) | 2026-12-21 | npm, dev |
| undici | 8.11.2 → 8.14.1 | High (4), Moderate (4) | GHSA-2m5v-pch6-74hx, GHSA-4w7w-5xrc-9h26, GHSA-qrxm-fqhp-jwvm, GHSA-xjj6-f33q-929c (High) ; GHSA-4qv8-2p9j-2685, GHSA-55wc-3pg8-jfw6, GHSA-9fm3-97px-rjf6, GHSA-f72v-6w45-q472 (Moderate) | 2026-12-21 | npm, dev |
| css-what | 8.0.0 → 8.1.0 | Moderate (3) | GHSA-2xp8-p559-r942, GHSA-4x64-245j-54h4, GHSA-9j36-46c5-8qff | 2026-12-21 | npm, dev |
| fast-uri | 3.1.8 → 3.1.9 | Moderate (2), Low (2) | GHSA-w74x-v6f9-j3xg, GHSA-wjr9-j795-jxcr (Moderate) ; GHSA-333x-w4r6-6crp, GHSA-xhq7-xmqj-769h (Low) | 2026-12-21 | npm, dev |
| minimatch | 10.2.5 → 11.0.13 | Moderate (2) | GHSA-c859-jr93-m5j4, GHSA-g3hv-75wg-m249 | 2026-12-21 | npm, dev |
| semver (deux copies) | copie de `@hey-api/shared` 7.8.4 → 7.8.6 (`overrides`) ; copie racine 7.8.5 → 7.8.6, avec `@angular/cli` et `@angular/build` 22.3.1 | Moderate | GHSA-rfgr-cjwv-66j6 | 2026-12-21 | npm, dev |

Les huit autres paquets Microsoft en 10.0.12 passent aussi en 10.0.16, pour rester sur la
même version de maintenance ; `Microsoft.OpenApi` les suit de 2.12.0 à 2.13.0, et
`web-angular/openapi.json`, régénéré par le build, ne change pas. Côté npm, `@angular/cli`
et `@angular/build` (22.2.2 → 22.3.1), `angular-eslint`, `typescript-eslint` et `eslint`
montent avec les paquets corrigés qu'ils tirent. Les versions imposées, avec la condition
de leur retrait, sont listées dans `security/README.md`, « Versions forcées ».

Le runtime .NET et le framework ASP.NET Core, qui fournit `Microsoft.Extensions.Identity.Core`
à l'API, ont eux aussi reçu les correctifs de ces avis en 10.0.16. Le dépôt ne les fige
pas : la CI installe la dernière 10.x (`setup-dotnet`, `dotnet-version: '10.x'`) et
le `Dockerfile` part des images `mcr.microsoft.com/dotnet/sdk:10.0` et `aspnet:10.0`. Une
image de l'API construite avec un runtime antérieur à 10.0.16 garde ces failles : la
reconstruire.

**Outils .NET locaux.** `dotnet list package` et `deps-audit.yml` ne regardent pas les
outils de `.config/dotnet-tools.json`, qui embarquent leurs propres bibliothèques (fichier
`*.deps.json` de chaque paquet d'outil, comparé aux avis d'OSV) :

| Outil | Version avant → après | Bibliothèque embarquée | Avis | Publié le |
|---|---|---|---|---|
| `cyclonedx` (SBOM de `release.yml`) | 6.2.0 → 6.3.2 | System.Security.Cryptography.Pkcs 8.0.1 → 8.0.2 | GHSA-846f-f764-76mx (High), GHSA-2fmv-rv2c-59x7 (Moderate) | 2026-11-20 |
| `dotnet-stryker` (`stryker.yml`) | 5.0.0 → 5.2.0 | System.Security.Cryptography.Pkcs 9.0.0 → 10.0.15 ; System.Security.Cryptography.Xml 9.0.0 et MessagePack 2.5.302 ne sont plus embarqués | Pkcs : les deux mêmes ; Xml : 11 avis ; MessagePack : GHSA-qhrr-8q5h-9q3h (Moderate) | 2026-11-29 |

Les deux outils ont été lancés avec leur nouvelle version : le SBOM du backend se génère,
et la mutation du Domain donne un score de 87,86 %, au-dessus du seuil `break` (60).
`dotnet-reportgenerator-globaltool` 5.5.11 embarque System.Text.Json 10.0.10, visé par
GHSA-jhxf-6qff-p2jg et GHSA-mr7c-36pq-2g89 (High) ; ses versions 5.6.x embarquent
System.Text.Json 11.0.0, visé lui aussi (corrigé en 11.0.1) : il reste en 5.5.11 (§5).

**Avis braces, suivi par la revue précédente.** GHSA-vfj7-8cjw-p6xm a été retiré de la
GitHub Advisory Database le 2026-10-23 (« Withdrawn Advisory », champ `withdrawn` de
[l'avis dans OSV](https://osv.dev/vulnerability/GHSA-vfj7-8cjw-p6xm)). `npm audit` ne le
cite plus, alors que braces 3.0.3 reste dans l'arbre, tiré par stylelint 17.16.0. Il sort
du suivi.

**Vérification** : `dotnet list Saas.slnx package --vulnerable --include-transitive` ne
signale aucun paquet, et `npm audit` (dépendances de développement comprises) ne signale
aucune vulnérabilité. Ni l'un ni l'autre ne couvre les outils .NET locaux, vérifiés à part
ci-dessus. Build et tests : le build Release, `dotnet format --verify-no-changes`,
les 133 tests unitaires, `npm run check`, les 195 tests Vitest et `npm run build` passent.
Les tests d'intégration et les parcours Playwright tournent dans la CI de la PR.

## 3. Tableau des exceptions actives

Aucune.

## 4. Dépendances ≥ 2 versions majeures de retard

| Package | Version actuelle | Dernière stable | Décision | Justification |
|---|---|---|---|---|
| `@types/node` | 24.19.1 | 26.6.12 | Gardée | Les types suivent la version de Node de la CI (24) ; `dependabot.yml` ignore ses montées majeures |

Montées d'une version majeure en attente : .NET 11 (les paquets Microsoft, Npgsql et
`Microsoft.Extensions.Caching.Hybrid` en 11.x, `dotnet-ef` 11, PR #91), MailKit 5
(PR #92), Serilog.AspNetCore 11 (PR #87), TypeScript 7 (suit Angular), jsdom 31,
stylelint 18 avec `stylelint-config-standard-scss` 18.

## 5. Actions ouvertes

- [ ] Après la fusion de cette PR, revoir les PR Dependabot ouvertes (#49, #51, #57, #59,
      #62, #78, #82, #83, #87, #88, #89, #90, #91, #92) : fermer celles que cette PR rend
      inutiles, reprendre les autres
- [ ] Décider de la migration vers .NET 11 (et de ses paquets 11.x), puis de MailKit 5
      et de Serilog.AspNetCore 11
- [ ] Réexaminer les `overrides` npm à chaque montée de `@hey-api/openapi-ts`, et les versions
      NuGet imposées à chaque montée de `Microsoft.IdentityModel.Tokens` ou de MailKit
      (`security/README.md`, « Versions forcées »)
- [ ] Vérifier que le job planifié de `deps-audit.yml` du lundi qui suit la fusion repasse au vert
- [ ] Monter `dotnet-reportgenerator-globaltool` dès qu'une version embarque System.Text.Json
      11.0.1 ou plus (ou une 10.0.16 ou plus), publiée depuis au moins 7 jours
- [ ] Ajouter à la revue datée le contrôle des outils .NET locaux, que `deps-audit.yml` ne voit pas

Actions de la revue du 2026-10-10 : le premier run planifié a tourné le 2026-10-12, vert
(run #51) ; xunit.v3 est en 4.0.1 et vitest avec `@vitest/coverage-v8` en 5.0.3 ; l'avis
braces est clos ci-dessus ; la PR #22 (groupe `nuget-minor-patch`) a été fermée sans fusion le 2026-10-10,
et les mises à jour NuGet en attente sont celles des PR Dependabot ouvertes ; l'override
js-yaml reste en place.

## 6. Santé des contrôles

- **`dotnet-audit`** (deps-audit.yml) — dernier run où l'audit a tourné et réussi : 2026-12-07 (run #95, PR Dependabot `nuget-minor-patch`) ; sur `main`, le dernier vert est le run planifié #51 du 2026-10-12
- **`npm-audit`** (deps-audit.yml, web-angular) — dernier run où l'audit a tourné et réussi : 2026-10-26 (run #59, PR Dependabot du groupe `angular`) ; sur `main`, le run planifié #51 du 2026-10-12
- **Runs rouges depuis la dernière revue** : 51 sur 63 runs qui ont audité, dont les dix runs planifiés sur `main` du 2026-10-19 au 2026-12-21 (runs #56 à #109)
- **PR Dependabot fusionnées depuis la dernière revue** : 2 (#27, #41)

## 7. Validation

- Réviseur : Pierre-Eric Tessa, par la fusion de la PR qui ajoute cette revue
- Décision globale : merge/release autorisé ; aucune exception active
