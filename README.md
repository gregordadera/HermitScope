# HermitScope

**Code intelligence for Rust over MCP.**

> **Status: in development.** There is no release yet, and nothing to install. Star or watch this repository to
> hear when the first version is out.

## What it is meant to become

HermitScope is being built as a local [MCP](https://modelcontextprotocol.io) server for Rust projects. It will read a crate
or a Cargo workspace and let your AI agent ask about its structure instead of searching through files:

- which modules, structs, enums, traits and functions a project has, and where they are declared,
- how they hang together: which type implements which trait, what a crate depends on, who calls whom,
- and the whole project as one code model, written as a JSON file in the open `codecivitas.model/0.1` format.

Any tool can read that model. [CodeCivitas](https://github.com/gregordadera/CodeCivitas) shows it as a city you can
walk through with your agent, and a Rust service can stand next to a TypeScript frontend or a C# backend in the same
world.

## Safe with projects you do not trust

Reading a project must never run it. Like every analyzer for CodeCivitas, HermitScope will:

- never build, test or run the project, never run `build.rs` or procedural macros, and never download crates;
- read `Cargo.toml` and `Cargo.lock` as data only;
- read nothing outside the project and write nothing but the model you ask for.

## License

Free and open source under the [Apache License 2.0](LICENSE). Copyright © 2026 Gregor Dadera.

## Made for CodeCivitas

HermitScope writes its model for [CodeCivitas](https://github.com/gregordadera/CodeCivitas), which shows code as a city
you can walk through with your AI agent. CodeCivitas lists every analyzer it can show, with its languages and status:
[Where do the facts come from?](https://github.com/gregordadera/CodeCivitas#where-do-the-facts-come-from)

*HermitScope is not affiliated with the Rust project or the Rust Foundation.*
