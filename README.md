# rclone Cloud Storage Setup Guide: How to Configure PikPak with rclone, Mount It as a Local Drive, Sync to Google Drive or S3, and Automate Offline Downloads — Plus Full PikPak Pricing Breakdown

If you've been using rclone to manage cloud storage, you already know the drill. You find a provider, configure a remote, run a few commands, and suddenly files start moving themselves around the internet without you having to think about it. It's one of those tools where once you get it, you wonder how you lived without it.

Here's the thing though — most people pair rclone with the usual suspects. Google Drive, Amazon S3, Backblaze B2, OneDrive. All solid choices. But there's a cloud storage backend in rclone's lineup that a lot of people haven't explored yet, and it does something none of those others can: **server-side downloading**.

That backend is PikPak. And the combination of rclone + PikPak is genuinely underrated.

---

## What Is rclone, and Why Does the Backend Choice Matter?

rclone describes itself as a command-line program to manage files on cloud storage. That's technically accurate but undersells it. It's more like a universal adapter for the cloud — supports 70+ storage backends, handles copying, syncing, moving, mounting, encrypting, and comparing files across any combination of them.

The backend you choose matters because different providers have different strengths. S3 is cheap and durable but has no smart download features. Google Drive is excellent for documents and collaboration but doesn't do anything interesting with the files themselves. Backblaze B2 is rock-bottom cheap for cold storage but not built for interactive use.

PikPak is different from all of them in one specific way: when you add a URL to PikPak (a magnet link, a direct HTTP link, a Telegram file), PikPak's servers do the downloading. Not your machine. Not your bandwidth. Their infrastructure grabs the file at enterprise speeds, and it lands in your private cloud drive. Your device is completely uninvolved.

Hook rclone up to that, and you've got a cloud storage system that can autonomously acquire files via server-side downloads, sync them to any other backend you name, and mount as a local filesystem on your server or workstation. That's a stack that no single cloud provider offers out of the box.

---

## Prerequisites: What You Need Before Starting

Before getting into the configuration, make sure you have these three things sorted:

- **A PikPak account** — free tier works fine for initial testing, but Premium unlocks the full speed tier (more on that below). 👉 [Register for PikPak with invitation code 74098243](https://bit.ly/PIkpak) — new signups through this link have a chance to receive a free Premium trial.
- **rclone v1.62 or later** — the PikPak backend was added in v1.62 as a Tier 1 (production-grade) backend. The latest stable release is recommended.
- **Your PikPak login credentials** — the email and password used to sign into your account. If you registered via Google or Apple SSO and don't have a password set, go to PikPak account settings and create one before proceeding.

---

## Step 1: Install rclone

Head to the official rclone site and grab the binary for your operating system. On Linux and macOS, there's a one-liner install script:

bash
curl https://rclone.org/install.sh | sudo bash


On Windows, download the ZIP from the rclone website, extract it, and add the folder to your system PATH.

Verify the installation:

bash
rclone version


You should see a version number and build details. If rclone is v1.62 or above, the PikPak backend is available.

---

## Step 2: Configure PikPak as an rclone Remote

Run the interactive configuration wizard:

bash
rclone config


Follow the prompts. When asked what type of storage to configure, scroll through the list until you find **PikPak** (listed as `pikpak`). Enter the number next to it.


No remotes found, make a new one?
n) New remote
s) Set configuration password
q) Quit config
n/s/q> n

Enter name for new remote.
name> pikpak

Option Storage.
Type of storage to configure.
XX / PikPak
   \ (pikpak)
Storage> XX

Option user.
Pikpak username.
user> your@email.com

Option pass.
Pikpak password.
y) Yes, type in my own password
y/g> y
Enter the password:
password:
Confirm the password:
password:

Edit advanced config?
y/n> n


rclone authenticates against PikPak's API, stores an encrypted token, and saves the remote. The final output looks like:


Configuration complete.
Options:
- type: pikpak
- user: your@email.com
- pass: *** ENCRYPTED ***
- token: {"access_token":"eyJ...","token_type":"Bearer","refresh_token":"os..."}
Keep this "remote" remote? y/e/d> y


Done. Your PikPak account is now accessible as an rclone remote named `pikpak`.

---

## Step 3: Verify the Connection and Browse Files

Run a quick list to confirm things are working:

bash
rclone ls pikpak:


Or show top-level directories:

bash
rclone lsd pikpak:


If you can see your PikPak folder structure, you're good to go. Auth errors at this stage usually mean a wrong password — double-check your login credentials and re-run `rclone config`.

---

## Step 4: Core rclone Operations with PikPak

This is where the actual utility starts. Here's a practical rundown of the most useful operations:

**Copy files from PikPak to your local machine:**

bash
rclone copy pikpak:MyFolder /local/destination -P


The `-P` flag shows live progress — speed, files transferred, ETA. Useful when you're moving large files and want to see what's happening.

**Sync PikPak to Google Drive (cross-cloud migration):**

bash
rclone sync pikpak:Movies gdrive:PikPak-Backup/Movies -P


This mirrors your PikPak `Movies` folder to Google Drive. Files deleted from PikPak will also be deleted from the destination — use `rclone copy` instead if you want one-way transfer without deletions.

**Copy PikPak content to Amazon S3:**

bash
rclone copy pikpak:Archive s3:my-bucket/pikpak-archive --transfers 4


`--transfers 4` runs 4 files simultaneously. Useful when transferring many smaller files to saturate available bandwidth.

**Dry-run before committing to a sync:**

bash
rclone sync pikpak:Folder gdrive:Backup --dry-run


Always worth running before a real sync on large archives. Shows exactly what would change without actually changing anything.

---

## Step 5: Mount PikPak as a Local Filesystem

Mounting PikPak gives you a local folder or drive letter that maps directly to your cloud storage. Files appear as local — you can browse them in a file manager, run scripts against them, or stream media through Plex or Jellyfin without needing to download first.

**On Linux:**

bash
mkdir -p ~/pikpak-mount
rclone mount pikpak: ~/pikpak-mount --vfs-cache-mode writes &


**On macOS** (requires macFUSE):

bash
rclone mount pikpak: ~/pikpak-mount --vfs-cache-mode writes &


**On Windows** (requires WinFsp):

bash
rclone mount pikpak: P: --vfs-cache-mode writes


After mounting, your PikPak storage appears as a directory or drive. To unmount on Linux:

bash
fusermount -u ~/pikpak-mount


The `--vfs-cache-mode` flag controls how rclone handles local caching. Here's the quick breakdown:

| Mode | Behavior | Best For |
| --- | --- | --- |
| `off` | No local caching | Read-only browsing, minimal disk use |
| `minimal` | Cache files being read | Light streaming |
| `writes` | Cache writes before uploading | General use — recommended starting point |
| `full` | Full local cache | Heavy read/write workloads |

For most use cases, `--vfs-cache-mode writes` is the right starting point.

---

## Step 6: Trigger PikPak Offline Downloads via rclone

This is the feature that makes the rclone + PikPak stack uniquely powerful. rclone can tell PikPak to start an offline download task — you pass a URL, PikPak's servers handle the download, and the file lands in your specified folder.

bash
# Queue a download to a specific PikPak folder
rclone backend addurl pikpak:MyDownloads https://example.com/file.zip

# Queue a download with a custom filename
rclone backend addurl pikpak:MyDownloads https://example.com/file.zip -o name=custom-name.zip


If the target folder path doesn't exist, PikPak defaults to the "My Pack" folder. This command works great in scripts — you can queue up batches of URLs from a text file, pipe them through a cron job, or trigger them from CI/CD pipelines without touching a browser.

---

## Step 7: Cloud-Side Decompression

PikPak supports decompressing ZIP, RAR, and 7z archives directly in the cloud. rclone exposes this via the `decompress` backend command:

bash
# Decompress an archive in a PikPak folder
rclone backend decompress pikpak:Downloads archive.zip

# Decompress with password
rclone backend decompress pikpak:Downloads archive.zip -o password=yourpassword

# Decompress and delete source archive when done
rclone backend decompress pikpak:Downloads archive.zip -o delete-src-file


The extracted files land in the same PikPak folder. No local bandwidth required — the entire operation runs on PikPak's servers. For anyone who regularly deals with packed archives, this is a meaningful quality-of-life feature.

---

## PikPak Advanced rclone Options Worth Knowing

The PikPak backend has several advanced flags that are useful in specific scenarios:

| Option | What It Does | Default |
| --- | --- | --- |
| `--pikpak-root-folder-id` | Set a non-root folder as rclone's starting point | blank (uses root) |
| `--pikpak-use-trash` | Send deleted files to trash instead of permanent delete | `true` |
| `--pikpak-trashed-only` | Show only trashed files | `false` |
| `--pikpak-no-media-link` | Use original file links instead of media links (avoids some link errors) | `false` |
| `--pikpak-chunk-size` | Chunk size for multipart uploads | 5Mi |
| `--pikpak-upload-concurrency` | Concurrent chunks for multipart uploads | 4 |
| `--pikpak-upload-cutoff` | File size threshold to switch to chunked upload | 200Mi |
| `--pikpak-user-agent` | Override the HTTP user agent for API requests | Firefox 129 |

For scripting in cron jobs or CI environments, credentials can be passed via environment variables instead of a config file:

bash
export RCLONE_PIKPAK_USER="your@email.com"
export RCLONE_PIKPAK_PASS="$(rclone obscure yourpassword)"


Note that `RCLONE_PIKPAK_PASS` must be obscured — rclone won't accept plain-text passwords via environment variable. Run `rclone obscure yourpassword` to generate the obscured version.

---

## PikPak Pricing: Free vs Premium Plans

rclone works with a free PikPak account, but the experience is noticeably different at the Premium tier. Here's the complete plan breakdown based on the official PikPak pricing page:

PikPak operates two Premium tiers — **Global Premium** (for users in the US, Canada, UK, Japan, South Korea, Germany, France, Australia, and ~20 other developed countries) and **Regional Premium** (for users everywhere else). The difference is download speed and regional restrictions: Global Premium delivers up to 20 MB/s with no regional caps, Regional Premium delivers up to 8 MB/s and gets speed-capped if you travel to a Global Premium country. Both tiers include the same 10TB storage and all core features.

| Plan | Storage | Monthly Price | Annual Price | Download Speed | Purchase Link |
| --- | --- | --- | --- | --- | --- |
| Free | 6 GB | $0 | $0 | Standard | — |
| Regional Premium Monthly | 10 TB | $5.79/mo | — | Up to 8 MB/s |  [Get Regional Monthly](https://bit.ly/PIkpak) |
| Regional Premium Annually | 10 TB | ~$4.80/mo effective | $57.59/yr | Up to 8 MB/s |  [Get Regional Annual](https://bit.ly/PIkpak) |
| Global Premium Monthly | 10 TB | $8.09/mo | — | Up to 20 MB/s |  [Get Global Monthly](https://bit.ly/PIkpak) |
| Global Premium Annually | 10 TB | ~$5.33/mo effective | $63.99/yr | Up to 20 MB/s |  [Get Global Annual](https://bit.ly/PIkpak) |

PikPak automatically detects your region at checkout and shows the appropriate tier. You don't need to pick one manually.

The annual plan saves you meaningfully over paying month-to-month (about 17% for Regional, about 34% for Global). For anyone using PikPak as part of a regular rclone workflow, the annual plan is the obvious pick — the math isn't close.

---

## How PikPak Compares to Other rclone Cloud Storage Backends

When people ask what cloud storage works best with rclone, the usual answers are Google Drive (familiar, generous free tier, good API), Backblaze B2 (cheapest per-GB for cold storage), and Amazon S3 (industry-standard, most tooling). All solid choices depending on the use case.

PikPak sits in a different category entirely — it's not competing on pure storage cost or enterprise compliance. It wins on a specific workflow: you need files to appear in cloud storage quickly, from various internet sources, without involving your local machine or bandwidth. Nothing else in rclone's supported backends does that.

| | PikPak Premium | Google Drive (2 TB) | Backblaze B2 | Amazon S3 |
| --- | --- | --- | --- | --- |
| Storage | 10 TB | 2 TB | Pay-per-GB | Pay-per-GB |
| Server-side downloading | ✅ Yes | ❌ No | ❌ No | ❌ No |
| Torrent / magnet link support | ✅ Yes | ❌ No | ❌ No | ❌ No |
| Cloud-side decompression | ✅ Yes | ❌ No | ❌ No | ❌ No |
| WebDAV access | ✅ Yes | ❌ No | ❌ No | ❌ No |
| 4K video streaming | ✅ Yes | ⚠️ Limited | ❌ No | ❌ No |
| Document collaboration | ❌ No | ✅ Yes | ❌ No | ❌ No |
| Annual cost (approx) | $58–$64/yr | ~$100/yr | Variable | Variable |

The picture is clear: for the specific combination of large-capacity private cloud storage + rclone integration + server-side downloading, PikPak is the most capable option available. For collaboration and productivity workflows, Google Drive still wins.

---

## Troubleshooting Common rclone + PikPak Issues

**Auth errors after initial setup:** PikPak access tokens expire periodically. rclone handles automatic refresh using the stored refresh token, but if you hit persistent auth failures, re-run `rclone config` and reconnect the remote.

**"Invalid credentials" on first run:** Verify your password is the one used to log into PikPak directly. If you originally signed up with Google or Apple, you may not have a standalone password — set one in PikPak account settings before configuring rclone.

**Slow transfers with many small files:** Add `--transfers 8` or higher to run more concurrent file transfers. Default is 4. For large numbers of small files, higher parallelism makes a noticeable difference.

**Mount disappears after reboot:** `rclone mount` doesn't persist across restarts by default. Set it up as a systemd service on Linux or a startup item on Windows/macOS. The rclone documentation includes systemd service file templates.

**Hash shows as empty:** PikPak sometimes returns empty MD5 hashes for files added via offline download. This is a documented limitation of the PikPak backend — it doesn't affect file integrity, just means rclone can't do hash-based verification for those files.

**Files not appearing after offline download completes:** The rclone cache may not have updated yet. Run `rclone ls pikpak:YourFolder` to force a fresh directory listing.

---

## Getting Started: Register and Set Up in Under 10 Minutes

Setup is fast. Here's the full sequence from zero to a working rclone + PikPak configuration:

1. 👉 [Register a PikPak account with invitation code 74098243](https://bit.ly/PIkpak) — new accounts registered through this link have a chance at a free Premium trial period, which gives you full-speed access to test before committing to a paid plan
2. Download and install rclone (v1.62 or later)
3. Run `rclone config`, select PikPak as backend type, enter your login credentials
4. Run `rclone lsd pikpak:` to verify the connection
5. Start using rclone commands — `copy`, `sync`, `mount`, `backend addurl` — against your PikPak remote

The free 6 GB tier is enough to test the full workflow including offline downloads, mounting, and transfers to other backends. If the workflow fits, upgrading to Premium is where the storage capacity and speeds make it a permanent part of your setup.

👉 [View current PikPak Premium plans and pricing](https://bit.ly/PIkpak)

---

## Wrapping Up

rclone is already a powerful tool for cloud storage management. Pairing it with PikPak adds a capability that no other backend offers — server-side acquisition of files from URLs, magnets, and torrents, landing directly in a 10 TB private cloud drive, immediately accessible for rclone to sync, mount, or transfer anywhere.

The configuration takes five minutes. The rclone commands are the same ones you already know. And the addition of PikPak's offline download engine to your rclone stack covers a gap that Google Drive, S3, and every other mainstream backend simply can't fill.
