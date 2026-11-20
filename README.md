# SolidCraft desktop on Selkies

Streams the **SolidCraft Linux desktop** to your browser using
`ghcr.io/linuxserver/baseimage-selkies:debiantrixie`. This is not SolidCraft's
separate web app. The image installs the upstream `.deb`, verifies its release
SHA-256 checksum.

## Build and run

```sh
docker compose up -d
```

Open **<https://localhost:3001>** and accept the base image's self-signed certificate.
The port binds to loopback only: for a remote Docker host use an SSH tunnel,
e.g. `ssh -L 3001:localhost:3001 user@docker-host`. HTTP port 3000 is not published.

`/config` is a named volume containing settings and saved files. Save projects
there, or add a separate project volume. `docker compose down` preserves data;
`docker compose down -v` deletes it. Set `PUID`, `PGID`, and `TZ` in your shell or
`.env` to match your host. Do not override the base image's user or entrypoint;
it handles permissions and starts the application as the unprivileged `abc` user.

## GPU setup

Rendering SolidCraft and encoding the browser stream are separate GPU tasks.
Selkies auto-detects mounted GPUs. Mesa Vulkan/OpenGL libraries are included;
the Docker **daemon host** needs a working GPU driver. No privileged container,
host display socket, or FUSE is required.

### Verify and troubleshoot

```sh
docker compose logs --tail=200 solidcraft
docker compose exec solidcraft vulkaninfo --summary
# Intel / AMD encoder capabilities
docker compose exec solidcraft vainfo
# NVIDIA visibility (NVIDIA override only)
docker compose exec solidcraft nvidia-smi
```

Check the Vulkan device name: `llvmpipe`/`lavapipe` means software rendering, not
hardware acceleration. Check SolidCraft's graphics settings/adapter information
and startup logs too; a working encoder alone does not prove CAD rendering uses
the GPU. Test a model interactively before relying on acceleration.

SolidCraft normally selects its backend automatically. If necessary, add
`WGPU_BACKEND=vulkan` or `WGPU_BACKEND=gl` to the service environment to test a
specific backend. An explicit backend disables automatic fallback. The image
defaults to native Wayland; set `PIXELFLUX_WAYLAND=false` to test the X11 stack.
Both session types have autostart and right-click relaunch menu entries.

The base image copies launcher/menu defaults into `/config` **only on first
run**. Existing customized files are retained across rebuilds; use a separate
fresh volume to test changed defaults without deleting your projects.

## References

- [SolidCraft downloads](https://github.com/tangency-labs/solidcraft/releases)
- [Selkies base images](https://docs.linuxserver.io/selkies/components/baseimages/)
- [Building custom Selkies images](https://docs.linuxserver.io/selkies/developer-guide/building-images/)
- [Selkies GPU acceleration](https://docs.linuxserver.io/selkies/user-guide/gpu/)
