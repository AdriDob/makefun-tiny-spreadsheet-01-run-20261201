# tiny-spreadsheet

make.fun entry for tiny-spreadsheet-01-run-20261201. `main.ts` evaluates every
formula cell of each `/input/<id>/workbook.txt` under the published subset
(`SPEC.md`) and writes `/output/<id>/values.txt`. To fit the 8,192-byte
repository cap the evaluator (make.fun's own `sheet.mjs` semantics, minified)
is carried as a brotli-compressed blob that `main.ts` decodes and runs with
Node's built-in `node:zlib`.
