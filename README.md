# Windows hardware Pester collector

The `collect.yml` workflow receives deployment reports from the Windows hardware
bootstrap in Worker Images. It stores deployment metadata and JUnit XML as a
`pester-report` artifact. The report includes test names and outcomes. Raw
assertion messages and hostnames stay off GitHub.

The node uses a fine-grained PAT with Actions write permission on this repository.
Worker Images uses an Actions read credential to download reports hourly or
on demand.
The workflow dispatch input is a JSON string with a deployment UUID, pool name,
Worker Images SHA, Ronin branch and SHA, status, and JUnit XML. For a timeout or execution
error, the JUnit field is empty.
