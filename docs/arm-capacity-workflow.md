# Hunting for Arm capacity with GitHub Actions

Oracle often has no free `VM.Standard.A1.Flex` capacity, so `provision.ps1` has to keep retrying,
sometimes for days. Instead of leaving a laptop on, the
[`Hunt for Arm capacity`](../.github/workflows/arm-capacity.yml) workflow runs the same script on
GitHub's runners:

- Each run retries the launch for about 5.5 hours. When it finds no capacity it ends green and
  starts the next run itself, so the hunt never pauses.
- After an unexpected error the run goes red, waits 5 minutes and starts the next one. If that one
  fails too, the chain stops there, so a lasting problem can't fail over and over.
- A 6-hourly schedule restarts the chain if it ever breaks, for example after two red runs.
  (GitHub delays and sometimes drops scheduled runs, so the schedule alone left long gaps.)
- Each attempt is one launch request. The OCI CLI's own retries are off for the launch, because
  they turned each attempt into a burst of up to 7 requests and tripped Oracle's rate limit.
- **"Rate limited by Oracle" is normal.** Oracle caps launch requests per user and doesn't say
  where the cap is. In practice the hunt gets about 28 capacity checks an hour, or 150 a run.
  That cap sets how many checks you get. Asking faster only adds refusals.
  The script doubles its wait after each refusal (up to 10 minutes) and eases back 10% after
  each normal answer, so it settles just above the cap and few requests are refused.
- Oracle sometimes answers `LimitExceeded` while it's out of capacity, even with no Arm VM. The
  script rides that out and only stops after 5 in a row.
- Each run's summary shows what it did, for example
  `Gave up after 175 attempts: 150 capacity checks, 25 rate-limited (320 min)`.
  **Capacity checks** is the number that matters.
- When the VM launches, it posts to Discord (if `DISCORD_WEBHOOK_URL` is set) and turns the
  workflow off. It does the same if it finds the Arm VM already exists, in case the run that
  launched it failed before it could post.
- The script's guardrails still apply: at most one A1 instance, at most 2 OCPU / 12 GB, and a
  re-check before every launch attempt.

The repo is public, so its Actions minutes are free, but **its logs are public too**. Every OCID,
the key and the admin IP come from secrets, which GitHub masks in logs, and the script never
prints the VM's IP. Logs do show the availability domain, the image name and the last 6
characters of the compartment OCID.

## One-time setup

### 1. Add the repository secrets

Go to GitHub → the repo → Settings → Secrets and variables → Actions → **New repository secret**.
Most values are in your `~/.oci/config` (the scoped IAM user's profile) and
`infra/oci/settings.json`.

| Secret | Value |
|---|---|
| `OCI_USER_OCID` | `user=` from `~/.oci/config` |
| `OCI_TENANCY_OCID` | `tenancy=` |
| `OCI_FINGERPRINT` | `fingerprint=` |
| `OCI_REGION` | `region=`, for example `ca-toronto-1` |
| `OCI_PRIVATE_KEY` | the whole contents of the file at `key_file=`, including the `-----BEGIN` / `-----END` lines |
| `OCI_KEY_PASSPHRASE` | *(optional)* only if that key has a passphrase |
| `OCI_COMPARTMENT_OCID` | `compartmentId` from `settings.json` |
| `OCI_ADMIN_CIDR` | `adminCidr` from `settings.json`, for example `203.0.113.10/32` |
| `SSH_PUBLIC_KEY` | the contents of `~/.ssh/oracle_mc.pub` (the **.pub** file, never the private key) |
| `DISCORD_WEBHOOK_URL` | *(optional)* a Discord channel webhook, to hear when the VM is up or a run fails |

Or, with the [GitHub CLI](https://cli.github.com/) from PowerShell in the repo folder:

```powershell
Get-Content -Raw ~/.oci/oci_api_key.pem | gh secret set OCI_PRIVATE_KEY   # use your key_file path
Get-Content -Raw ~/.ssh/oracle_mc.pub   | gh secret set SSH_PUBLIC_KEY
gh secret set OCI_USER_OCID          # each one prompts for the value
gh secret set OCI_TENANCY_OCID
gh secret set OCI_FINGERPRINT
gh secret set OCI_REGION
gh secret set OCI_COMPARTMENT_OCID
gh secret set OCI_ADMIN_CIDR
gh secret set DISCORD_WEBHOOK_URL    # optional
```

Optional repository **variables** (not secrets) override the VM size: `OCI_OCPUS` (default 2),
`OCI_MEMORY_GB` (12), `OCI_BOOT_VOLUME_GB` (100) and `OCI_UBUNTU_VERSION` (26.04). Keep the boot
volume plus the temporary VM's 50 GB within the free 200 GB.

This repo sets `OCI_OCPUS` to 1 and `OCI_MEMORY_GB` to 6: any slot that fits 2 OCPU / 12 GB also
fits the smaller size, so asking for less can only improve the odds. The VM can be resized later,
if Oracle has room. A change applies from the next run, not the one in progress.

### 2. Merge to `main`

GitHub only runs scheduled workflows from the default branch. Once the workflow is on `main`,
start the first run right away from Actions → *Hunt for Arm capacity* → **Run workflow**.

## Day to day

- **Is it working?** Actions → *Hunt for Arm capacity*. A green run with "No Arm capacity this
  run" in its summary is normal. A red run means a real error, such as a wrong secret or a free-tier
  limit. GitHub emails you about red runs, and they post to Discord too (if `DISCORD_WEBHOOK_URL` is
  set), saying whether the hunt restarted itself.
- **Your home IP changed:** update `OCI_ADMIN_CIDR`. Each run rewrites the security list from this
  secret, just as a local `provision.ps1` run does.
- **Is the Discord link still good?** Actions → *Check the Discord webhook* → **Run workflow**. It looks
  the webhook up without posting anything. Green means it works. Tick *Post a test message* to send one.
- **Stop hunting:** Actions → *Hunt for Arm capacity* → ⋯ → **Disable workflow**. The run in
  progress finishes, and the next one can't start.
- **GitHub turns off scheduled workflows after 60 days without a commit** to a public repo. If that
  happens, enable it again from the same menu.

## When the VM is up

The workflow has already disabled itself. On your laptop, run `./infra/oci/provision.ps1` once.
It finds the instance, launches nothing, and writes `infra/oci/state.json` with the new public IP.
Then carry on with `server/setup-minecraft.sh` and move the world over from the temporary VM.

On a 6 GB VM, pass `HEAP=3G` to `setup-minecraft.sh`. Its default of 6G is meant for 12 GB, and the
server claims its whole heap at startup, so it wouldn't fit.
