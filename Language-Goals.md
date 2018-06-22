## Goals

The goals of the `Wind` programming language can be outlined as follows:

### Speed, Performance

One goal of `Wind` is to provide, fast, effecient performance for a language with clean syntax. `Wind` does this by ensuring the following:

1. Linear, non-nested syntax.
2. Read in a context sensitive grammar.
3. Code can be parsed in linear time.
4. No virtual machine / AST needed.
5. No dynamic memory allocation.

One drawback of having no dynamic memory allocation of course is that during runtime memory cannot be expanded.