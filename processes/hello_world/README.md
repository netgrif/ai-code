# hello_world

Example application. It asks for a name, builds a greeting with an action, and
then asks whether the user is done; if not, it starts over.

## Processes

| Process id                | File              | Kind       | Purpose                                  | Roles                      | Immediate fields | Hash       |
|---------------------------|-------------------|------------|------------------------------------------|----------------------------|------------------|------------|
| `hello_world/hello_world` | `hello_world.xml` | standalone | Greet the user, repeat until they finish | default and anonymous role | `name`           | `f1c0fac1` |

Roles: the role ids; a global role is written `id (global)`.

Immediate fields: the field ids marked `immediate="true"` in the process, or `none`.
`name` identifies the case in the case list.

Hash: the file as the AI assistant last wrote or read it. A mismatch means someone
edited it since, for example in the builder.

## Global roles

None.

## Process map

```mermaid
flowchart LR
    hello_world("hello_world/hello_world<br/>standalone")
```

## Channels

None.

## Dependencies on other applications

None.

## Deploy order

1. `hello_world/hello_world`
