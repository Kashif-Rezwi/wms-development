# WMS development

Coordination for the Warehouse Management System take-home project. This
repository is not part of the assessment submission.

[PROJECT.md](PROJECT.md) owns scope, workflow, progress and handoffs.
[Design_Round.md](Design_Round.md) is the unchanged assignment brief.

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

Publish application commits before updating their pinned revisions here.
Use `develop` for ongoing work; promotion to `main` requires review and
authorization. Each application is intended to install and run independently;
its own README documents its implementation and setup status.
