# Dependency & vulnerability report

_Generated 2026-12-15T01:01:25Z by `scripts/dependency-report.sh`. Direct dependencies only;
transitive trees are pinned in the respective lock files._

## Go backend (`backend/`)

| Module | Pinned | Update available |
| --- | --- | --- |
 |  github.com/golang-jwt/jwt/v5 | v5.3.1 | v5.4.0 |
 |  github.com/oschwald/geoip2-golang | v1.13.0 | up to date |
 |  github.com/stellar/go-stellar-sdk | v0.8.0 | v0.9.0 |
 |  modernc.org/sqlite | v1.61.0 | v1.64.0 |

Vulnerability scan:
```
      #7: cmd/dmesh/main.go:437:26: dmesh.nodes calls json.Unmarshal
      #8: internal/tunnel/tunnel.go:300:68: tunnel.Dial calls json.Decoder.Decode, which calls json.Unmarshal
      #9: internal/tunnel/tunnel.go:300:68: tunnel.Dial calls json.Decoder.Decode, which calls json.Unmarshal
      #10: cmd/dmesh/main.go:437:26: dmesh.nodes calls json.Unmarshal

Vulnerability #5: GO-2026-4316
    Open redirect vulnerability in the RedirectSlashes middleware in
    github.com/go-chi/chi
  More info: https://pkg.go.dev/vuln/GO-2026-4316
  Module: github.com/go-chi/chi
    Found in: github.com/go-chi/chi@v4.1.2+incompatible
    Fixed in: N/A
    Example traces found:
      #1: internal/stellarx/client.go:17:2: stellarx.init calls operations.init, which eventually calls chi.init

Your code is affected by 5 vulnerabilities from 1 module and the Go standard library.
This scan also found 2 vulnerabilities in packages you import and 0
vulnerabilities in modules you require, but your code doesn't appear to call
these vulnerabilities.
Use '-show verbose' for more details.
```

## Web app (`web/`, Astro + React)

| Package | Pinned | Latest |
| --- | --- | --- |
| @astrojs/react | 7.1.1 | 7.1.10 |
| astro | 7.4.2 | 7.5.1 |
| react | 19.3.1 | up to date |
| react-dom | 19.3.1 | up to date |

Vulnerability scan (build toolchain advisories are noted separately; the deployed
site is a static build that ships only the React runtime, not the dev server):
```
css-what: Serializing deeply nested selector ASTs exhausts the call stack - https://github.com/advisories/GHSA-9j36-46c5-8qff
fix available via `npm audit fix`
node_modules/css-what
  css-select  2.1.0 - 6.0.0
  Depends on vulnerable versions of css-what
  node_modules/css-select
    svgo  >=2.0.0
    Depends on vulnerable versions of css-select
    Depends on vulnerable versions of css-what
    node_modules/svgo

4 moderate severity vulnerabilities

To address all issues, run:
  npm audit fix
```

## Soroban contract (`contract/`)

| Crate | Requirement |
| --- | --- |
| soroban-sdk | 29.0.1 |

```
cargo-audit runs in CI (non-blocking advisory check).
```
