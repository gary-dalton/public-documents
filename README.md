# Gary Dalton's Documentations

Documents I have written covering how-tos, tutorials, support, and technical documents.

Visit [Werkspc.com](https://werkspc.com/)



## Running locally

The dev container pins Hugo to the same version as `render-build.sh` and runs the one-time setup on create. If you're setting up by hand, run this once first:

```bash
git config --global --add safe.directory "$(pwd)"   # enableGitInfo needs git to trust the repo
npm ci                                              # PostCSS toolchain
```

Then, from the repo root:

```bash
hugo server -D --watch --poll 700ms --bind 0.0.0.0 --liveReloadPort=1313
```

- Open <http://localhost:1313>. VS Code forwards port 1313 from the container; if not, add it in the **Ports** tab.
- `-D` shows drafts locally. Render never builds drafts, so this is safe.
- Edits reload the browser automatically. Stop with `Ctrl+C`.

Deploys happen on push to `master`: Render runs `bash render-build.sh`. There is no local production build step.

## Dev container setup

### Runs as `vscode`, not root

The repo is bind-mounted, so files keep the numeric user ID of whoever wrote them. When the container ran as root, git and Hugo left root-owned files behind, and git on the host then failed with permission errors. `"remoteUser": "vscode"` (UID 1000) prevents that.

If a PC still has root-owned files from an older container, repair them once from the host, in the repo:

```bash
sudo chown -R "$(id -u):$(id -g)" .
```

Then run **Dev Containers: Rebuild Container** and check inside it:

```bash
id                                        # expect uid=1000(vscode), or your host UID
find /workspaces/werkspc -user root       # expect no output
```

### Claude Code login and chats

Claude Code's login, settings and chat history live in a Docker volume named `claude-config`, so they survive rebuilds. Sign in once per PC; nothing syncs between PCs.

To share the login with another project's dev container on the same PC, merge this into its `devcontainer.json` and rebuild:

```jsonc
"remoteUser": "vscode",
"mounts": [
  "source=claude-config,target=/home/vscode/.claude,type=volume"
],
"containerEnv": {
  "CLAUDE_CONFIG_DIR": "/home/vscode/.claude"
},
"onCreateCommand": "sudo chown -R vscode:vscode /home/vscode/.claude"
```

- If the image uses a different user, change the user and paths to match. It needs the same UID as `vscode` here, or the containers will fight over ownership of the volume.
- Any code running in a container with this volume can read the login token, so share it only with projects you trust.
- `docker volume rm claude-config` deletes the login and chats for every project on that PC. `docker volume prune -a` can too, if no container is using the volume.

### Keeping chats from an old root container

Containers built before this change kept chats in `/root/.claude`, which a rebuild deletes. To carry them over, run these on the host, using container IDs from `docker ps`:

```bash
# Before rebuilding (the backup folder must not exist yet; see below)
docker cp <old-id>:/root/.claude/projects ~/claude-projects-backup

# After rebuilding
docker exec -u root <new-id> mkdir -p /home/vscode/.claude/projects
docker cp ~/claude-projects-backup/. <new-id>:/home/vscode/.claude/projects/
docker exec -u root <new-id> chown -R vscode:vscode /home/vscode/.claude
```

If `~/claude-projects-backup` already exists, `docker cp` puts the new copy in a `projects` folder inside it instead of updating it, and Claude Code won't find those chats after the restore. To back up again, rename or delete the old backup first.
