# Status: Union VMs and servers

The Union VMs and the game servers the user and friends use. There is no project repo, so this file sits next to the project sheets. Written from the liaison chat and the liaison's live check on 2027-01-01; nothing was checked on the VMs for this file.

## Current state

Parked

Nothing is in progress. The base setup is finished and was verified across reboots:

- **Union public web VM** (Alpine, Docker, isolated from the home LAN and the storage VM): the Cloudflare Tunnel was connected on 2026-12-30 and a small "server is up" status page runs on it. Nothing is public yet, because the tunnel needs a domain managed in Cloudflare and none has been chosen. No app or GitHub repo has been deployed yet.
- **Union storage VM** (Ubuntu, Docker, ZFS mirror on two passed-through drives, healthy): Tailscale is installed but logged out. No cloud-storage app has been chosen, and no containers run. Only SSH from Union is allowed in.
- **Game servers:** three Minecraft servers run in Docker on Union, and the Space Engineers server runs on another PC. All were healthy at the last check in chat. The Minecraft 26.4 update waits for stable Paper and WorldEdit releases.

## Next step

None while parked. When the user has time (about 20 minutes), the useful user steps are: decide on a domain (or a free option) for the public web VM, and sign the storage VM in to Tailscale once the tailnet choice is settled.

## Open decisions

- Domain for the public web VM: buy one, use a free domain option, or keep it private for now. The user has not decided.
- Which cloud-storage app goes on the storage VM (candidates discussed: Nextcloud, Immich, FileBrowser). Not chosen.
- Which tailnet the storage VM joins. For the parked rulebook, the liaison recommended the user's own tailnet, sharing only this VM with friends and limiting them to HTTPS. Friends' access is on the escalation list, so the user decides.
- The drive that holds both VMs' OS disks showed weak SMART health (about 60%) on 2026-12-18. The plan was to copy the VM folder to a small SSD and give it the same drive letter. Not done yet. The cloud-storage data lives on the mirrored drives, which were healthy.
- Connection-flood protection for the Minecraft and Space Engineers relays: the user chose to wait until there is a domain.

## Waiting on

The user, for the domain choice, the Tailscale sign-in, and the cloud-storage app choice. None of these is urgent while the project is parked.

## How to resume

Ask the liaison for a fresh read-only check of both VMs and the servers, then pick up the open decisions above with the user.

## Last updated

2027-01-01
