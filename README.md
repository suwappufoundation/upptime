# Suwappu Status

Uptime monitor and status page for [Suwappu](https://suwappu.bot), powered by [Upptime](https://github.com/upptime/upptime).

[![Uptime CI](https://github.com/suwappufoundation/upptime/workflows/Uptime%20CI/badge.svg)](https://github.com/suwappufoundation/upptime/actions/workflows/uptime.yml)
[![Response Time CI](https://github.com/suwappufoundation/upptime/workflows/Response%20Time%20CI/badge.svg)](https://github.com/suwappufoundation/upptime/actions/workflows/response-time.yml)
[![Graphs CI](https://github.com/suwappufoundation/upptime/workflows/Graphs%20CI/badge.svg)](https://github.com/suwappufoundation/upptime/actions/workflows/graphs.yml)
[![Static Site CI](https://github.com/suwappufoundation/upptime/workflows/Static%20Site%20CI/badge.svg)](https://github.com/suwappufoundation/upptime/actions/workflows/site.yml)
[![Summary CI](https://github.com/suwappufoundation/upptime/workflows/Summary%20CI/badge.svg)](https://github.com/suwappufoundation/upptime/actions/workflows/summary.yml)

Status page: [status.suwappu.bot](https://status.suwappu.bot) <!--live status-->

<!--start: status pages-->
No checks recorded yet. The first successful Setup CI run fills this table.
<!--end: status pages-->

## How it runs

- Endpoints live in [`.upptimerc.yml`](.upptimerc.yml). Changing that file on `master` runs Setup CI, which records a first check, rebuilds this table and pushes the page to the `gh-pages` branch.
- The workflows use the built-in `GITHUB_TOKEN` with the permissions each one declares, so recording checks should not need a personal access token. Not yet proven: GitHub says that a push made with this token does not start a Pages build, so after a Static Site CI run, check that the live page changed.
- Uptime CI is scheduled every 5 minutes, but GitHub delays scheduled runs: from July to August 2026 the median gap here was about 50 minutes. Treat this page as a public record, not as paging.
- An endpoint that goes down opens an issue here, and the issue closes when it recovers.
- GitHub turns off schedules in a public repository after 60 days without activity. The daily response-time commit prevents that, so if it stops, check the Actions tab.
- To announce maintenance, open an issue from the Maintenance Event template.

## License

- Powered by [Upptime](https://github.com/upptime/upptime), code: [MIT](./LICENSE) © [Anand Chowdhary](https://anandchowdhary.com)
- Data in the `./history` directory: [Open Database License](https://opendatacommons.org/licenses/odbl/1-0/)
