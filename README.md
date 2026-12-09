# Windows hardware Pester collector

The `collect.yml` workflow receives deployment reports from the Windows hardware
bootstrap in Worker Images. It stores deployment metadata and JUnit XML as a
`pester-report` artifact. The report includes test names and outcomes. Raw
assertion messages and hostnames stay off GitHub.

The node uses a fine-grained PAT with Actions write permission on this repository.
Worker Images uses a separate Actions read credential to download the artifacts.
The workflow dispatch input is a JSON string with a deployment UUID, pool name,
Worker Images SHA, Ronin branch and SHA, status, and JUnit XML. For a timeout or execution
error, the JUnit field is empty.

After upload on `main`, the collector can dispatch the Worker Images report
for that collector run ID. Set the collector's
`HW_PESTER_WORKER_IMAGES_DISPATCH_TOKEN` secret to a credential with Actions
write on the Worker Images repository after its reporting workflow is on
`main`. With the secret unset, Worker Images can still pick up reports on its
hourly schedule.
