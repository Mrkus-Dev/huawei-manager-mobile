# Local mirror and build status

This repository preserves the upstream Huawei Manager Mobile project by Anggun Caksono (alrescha79-cmd). The MIT license and upstream credit remain intact. SignalDesk is the separate independently developed Android project.

The upstream release/test workflows depend on project-specific Firebase configuration, advertising settings, optional services, and signing credentials. This mirror has no verified independent configuration. Do not reuse another developer's private configuration or publish APKs under the upstream app identity. Do not put service credentials into a public repository. Public client configuration is not equivalent to a server-side secret.

The mirror metadata workflow checks project manifests and license presence without installing dependencies, executing application code, or accessing secrets. It is not an APK build. The independent SignalDesk APK is built in https://github.com/Mrkus-Dev/mrk-modem-manager/actions .

Before a separate build, review the upstream dependency lock, configure your own authorized services and application identity, use an isolated test environment, and preserve upstream license attribution. No production distribution or external service changes are performed by this mirror check.
