# Go rules

These rules apply only to Go projects, on top of the general rules in [AGENTS.md](AGENTS.md)
and, for new projects, [NEWPROJECTS.md](NEWPROJECTS.md).

## Preferred stack

- In an existing project, use what the project already uses. Do not migrate it to the stack
  below unless I ask.
- In a new project, use Go 1.27 and:
  - `fiber` for HTTP — take the setup from https://github.com/TeaDove/teasutils/tree/master/fiberutils
  - `gorm` for database access — take the setup from
    https://github.com/TeaDove/teasutils/tree/master/serviceutils/dbutils
  - `zerolog` for logging — take the setup from
    https://github.com/TeaDove/teasutils/tree/master/serviceutils/loggerutils
  - Error wrapping: `github.com/cockroachdb/errors` (`errors.Wrap`, `errors.Wrapf`).
  - CLI: `github.com/urfave/cli`.
  - Dependency injection: by hand, no DI framework.
  - Validation: `github.com/go-playground/validator`.
  - Configuration and secrets: `github.com/caarlos0/env`.
  - Layout: sources in `internal/`; `cmd/` only when there are several entry points; `pkg/` only
    for a library that someone else uses or will use. Modules follow [NEWPROJECTS.md](NEWPROJECTS.md).

## Definition of done

After every code change, before reporting the task as complete, you **must**:

1. `go build ./...` — confirm it compiles.
2. `go test ./...` (or the relevant packages) — confirm tests pass.
3. `golangci-lint run ./...` / `pre-commit run -a` - confirm lints work.

If the project has no golangci-lint config of its own (`.golangci.yml`, `.golangci.yaml`, `.golangci.toml`
or `.golangci.json`), use the one from dotfiles: `golangci-lint run --config ~/dotfiles/.golangci.yml ./...`.

Do not skip these steps, and don't rely on CI to catch what you missed.

## Code style

- Packages, files: lowercase + layer suffix (`userrepo`, `eventservice`), not (`user-service`, `event-service`)
- Prefer long variable names, e.g. `queue := NewQueue()`, not `q := NewQueue()`, with exceptions
  like `ctx`, `i` (in loops), method receivers such as `func (s Service)`, etc.
- Errors should always be wrapped, with minimal, low-cardinality context,
  e.g. `errors.Wrap(err, "open file")`, not `errors.Wrapf(err, "failed to open %s", path)`
- Name error variables `err`, unless that would cause shadowing or hide a wrapped/outer error you
  still need — only then use a qualified name (e.g. `jsonErr`)
- Always use the explicit two-line form. Never combine assignment and `nil` check in one `if` statement
- Global variables for mutable shared state are forbidden, but allowed in other cases, e.g. exported errors
- Follow the latest [wsl](https://github.com/bombsimon/wsl) rules where they are compatible with the project's rules.

## `new` with arbitrary expressions (Go 1.26)

`new` now accepts any expression, not just a type name. Use this to take the address of a computed value inline:

```go
// Before Go 1.26 — needed a temporary variable
name := "John"
field = &name

// Go 1.26 — inline is fine
field = new("John")
```

Do **not** "fix" these into temporary-variable form — that is a regression, not an improvement.

## Tests

- Test behavior that callers rely on. Make each test catch a specific regression and pass after refactors that
  preserve that behavior.
- Run the real code under test. Derive expected results from the contract. Assert outputs, errors, or side effects.
- Do not write duplicate tests or checks that only confirm language or framework guarantees. Do not test the absence of a removed feature.
- Remove production hooks used only by the deleted tests.
- Use `t.Context()`, not `context.Background()`.
- Always call `t.Parallel()` (and `tt.Parallel()` inside subtests).
- Never pass a message to an assertion.

Good:
```go
require.Equal(t, id, user.ID)
```

- Group several related cases into one table-driven test:
```go
func TestAvg(t *testing.T) {
    t.Parallel()

    testCases := []struct {
        name string
        arr  []int
        exp  float64
    }{
        {
            name: "same numbers",
            arr:  []int{2, 2, 2},
            exp:  2,
        },
        {
            name: "simple 3",
            arr:  []int{1, 2, 3},
            exp:  2,
        },
        {
            name: "negative values",
            arr:  []int{-2, 0, 2},
            exp:  0,
        },
    }

    for _, tc := range testCases {
        t.Run(tc.name, func(tt *testing.T) {
            tt.Parallel()

            require.InDelta(tt, tc.exp, avg(tc.arr), 0.00001)
        })
    }
}
```
