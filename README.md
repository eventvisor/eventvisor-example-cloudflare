# Eventvisor with Cloudflare Pages

An Eventvisor v1 project which builds, tests, and deploys a web Target to [Cloudflare Pages](https://pages.cloudflare.com/).

Use this repository as a reference for hosting generated Eventvisor datafiles on your own Cloudflare Pages project.

## Accessing datafiles

The generated web datafile from this repository is available at:

- https://eventvisor-example-cloudflare.pages.dev/eventvisor-web.json

The [`web` Target](./targets/web.yml) selects definitions tagged with `web`. Eventvisor v1 generates datafiles for Targets rather than tags, so the output is `eventvisor-web.json`.

### Usage with Eventvisor SDK

Install the v1 SDK and the Console module in your application:

```sh
npm install @eventvisor/sdk@1 @eventvisor/module-console@1
```

Load the deployed datafile and create an Eventvisor instance:

```js
import { createEventvisor } from "@eventvisor/sdk";
import { createConsoleModule } from "@eventvisor/module-console";

const DATAFILE_URL =
  "https://eventvisor-example-cloudflare.pages.dev/eventvisor-web.json";

const datafileContent = await fetch(DATAFILE_URL).then((res) => res.json());

const eventvisor = createEventvisor({
  datafile: datafileContent,
  modules: [createConsoleModule()],
});

await eventvisor.onReady();

await eventvisor.track("page_view", {
  url: window.location.href,
});
```

Learn more in the [JavaScript SDK documentation](https://eventvisor.org/docs/sdks/javascript/).

## Installation

This project uses Node.js 24 and Eventvisor CLI v1. Install its locked dependencies with:

```sh
npm ci
```

## Usage

### Lint

```sh
npm run lint
```

### Build datafiles

```sh
npm run build
```

The build writes `datafiles/eventvisor-web.json`.

### Test

```sh
npm test
```

Tests cover the `page_view` event schema and its transformed body for the browser destination.

## Cloudflare

The publish workflow builds the project and uploads the `datafiles` directory to Cloudflare Pages.

Create a Cloudflare Pages project named `eventvisor-example-cloudflare`, or update the project name in [the publish workflow](./.github/workflows/publish.yml).

## GitHub Actions

GitHub Actions lint, test, and build every change. Pushes to the default branch also deploy the generated datafile and commit the updated Eventvisor revision.

You can use the same commands with any other CI provider.

### Settings

Enable `Read and write permissions` under `Settings > Actions > General > Workflow permissions` so the publish workflow can commit the updated revision.

### Workflows

The workflows live in [`.github/workflows`](./.github/workflows):

- `checks.yml` validates branches before merging.
- `publish.yml` validates and deploys pushes to `main` or `master`.

### Secrets

Follow Cloudflare's [direct upload guide](https://developers.cloudflare.com/pages/how-to/use-direct-upload-with-continuous-integration/) and add these repository secrets under `Settings > Secrets and variables > Actions`:

- `CLOUDFLARE_ACCOUNT_ID`
- `CLOUDFLARE_API_TOKEN`

## Further reading

- [Eventvisor quick start](https://eventvisor.org/docs/quick-start/)
- [Targets](https://eventvisor.org/docs/targets/)
- [Building datafiles](https://eventvisor.org/docs/building-datafiles/)
- [Deploying to Cloudflare Pages](https://eventvisor.org/docs/deployment/cloudflare-pages/)
- [Migrating to Eventvisor v1](https://eventvisor.org/docs/migrations/v1/)
