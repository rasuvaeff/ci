# rasuvaeff/ci

Composite actions shared by the CI of the `rasuvaeff/*` PHP packages. A package
keeps its jobs, their names, the PHP matrix and service containers; the steps
live here, so a change to them is one commit instead of one pull request per
package.

| Action | What it does |
|---|---|
| `changes` | checkout, then outputs `run` and `mutation` for the changed files |
| `setup` | checkout, PHP, Composer cache, dependencies |
| `build` | `composer build`, or its reduced form on PHP 8.6 |
| `coverage` | tests with coverage, property regression corpus, mutation testing |
| `compatibility` | roave against the latest tag |
| `static-analysis` | Psalm and Rector |
| `zizmor` | audit of the package's workflows |
| `release` | tag and mutation verdict checks, GitHub release |

```yaml
- uses: rasuvaeff/ci/setup@v1
  with:
    php: '8.4'
    extensions: json, mbstring
- uses: rasuvaeff/ci/build@v1
```

`v1` is a branch, not a tag. It moves forward only, and only to a commit that
passed on `master` and in a pilot package. An incompatible change goes to `v2`.
Third-party actions in this repository are pinned to a commit SHA.
