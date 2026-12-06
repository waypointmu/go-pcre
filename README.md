# go-pcre

A pure-Go PCRE2-compatible regular-expression engine.

This is the engine previously embedded as `github.com/waypointmu/gtfparser/pcre`. It is MIT
licensed so it can be used by both closed-source and open-source consumers. The Unicode property
tables in `props_gen.go` were generated from PCRE2 10.47, whose notice is in `NOTICE` and
`LICENSES/PCRE2-LICENSE.md`.

## Use

```go
re, err := pcre.Compile(`(?i)hello`, pcre.Options{UTF: true})
if err != nil {
    // handle the compile error
}
m := re.Match("Hello", 0, false)
```

`Match` returns byte offsets, or nil when there is no match. `MatchErr` also reports the
backtracking limit. `CompileTF` and `MustCompileTF` apply TinyFugue's options.

## Status

The API is the same as `gtfparser/pcre`. The package is self-contained and uses only the Go
standard library. It is not yet tagged as a module release.

## Testing

```sh
go test ./...
```

## Licence

MIT. See `LICENSE` and `NOTICE`.
