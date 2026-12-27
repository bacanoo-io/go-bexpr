# Changes for Norca

This branch is go-bexpr after v0.1.16 (573c9ff) with one change for Norca. Tests: `TestExpressionParsing_NestedParentheses`.

- `grammar/grammar.peg`: each level of parentheses made the work of the parser four
  times as much, because `OrExpression` and `AndExpression` read their left operand
  once more when no operator follows it. They read it once now, and the operator with
  the right operand is optional. `Input` has no alternative of its own for an
  expression in parentheses, and a `)` that is missing is noticed where it should be,
  without a second pass. The syntax tree and the errors are the same as before.
- `grammar/grammar.go` is generated from it with pigeon
  v1.3.1-0.20261225143105-1746b832d2e2.

The limit of 2,000,000 steps is unchanged. As parentheses take few steps now, an
expression may nest tens of thousands of them, which takes about 5 KB of stack each. A
program that reads expressions of others should limit their length too.
