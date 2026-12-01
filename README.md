# WMS development

Coordination for the Warehouse Management System take-home project. This
repository is not part of the assessment submission.

[PROJECT.md](PROJECT.md) owns concise purpose, scope and key constraints,
overall status and the single lifecycle tracker.
[docs/development.md](docs/development.md) owns reusable procedures and document
ownership. Substantive stage work belongs under `docs/stages/`, starting with
[Stage 1 framing](docs/stages/stage-1-framing.md); create later stage documents
only when their work begins. [Design_Round.md](Design_Round.md) is the unchanged
assignment brief.

The applications have independent public repositories and are tracked here
as submodules pinned to specific commits:

- [wms-ui](https://github.com/Kashif-Rezwi/wms-ui): React + TypeScript frontend.
- [wms-api](https://github.com/Kashif-Rezwi/wms-api): Django REST Framework API.

## Checkout

```sh
git clone --recurse-submodules https://github.com/Kashif-Rezwi/wms-development.git
cd wms-development
git switch develop
git submodule update --init --recursive
```

Submodule checkout normally leaves the applications at detached commits.
Before changing an application, switch it to its development branch:

```sh
git -C wms-ui switch develop
git -C wms-api switch develop
```

Follow the [development and authorization rules](docs/development.md#development-expectations)
before changing or publishing work. Each application's own README documents
its implementation and independent setup status.
