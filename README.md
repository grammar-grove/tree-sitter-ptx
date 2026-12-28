# tree-sitter-ptx

[![CI](https://github.com/grammar-grove/tree-sitter-ptx/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-ptx/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for PTX (NVIDIA Parallel Thread Execution), maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

Forked from [jer-gremlin/tree-sitter-ptx](https://codeberg.org/jer-gremlin/tree-sitter-ptx). Upstream changes are merged in by
hand; the [polyrepo](https://github.com/grammar-grove/polyrepo) records the last synced commit.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Known limitations

The grammar covers a subset of PTX: directives, global, constant, local and parameter declarations, function and entry
signatures, instructions, labels, registers, literals and comments. Assembler syntax not in the grammar (`.reg`
declarations, curly-braced function bodies, semicolons and many opcode variants) is not parsed.

## Develop

Install [mise](https://mise.jdx.dev) and a C compiler, then:

```sh
mise install
mise run test     # generate the parser and run the tests
mise run verify   # the extra checks CI runs
mise run lint
mise run format
```

Change `grammar.js` and add a case under `test/corpus/` for every fix. Never rewrite published history: downstream
pins commits by SHA.

## License

[MIT](LICENSE), with the upstream author's copyright retained.
