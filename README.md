# LocalAI_toolbox

**A lightweight C toolbox that lets a local AI model manage your Debian machine.**
40 small single-purpose tools for apps, files, images, ISO files and USB boot drives,
plus an MCP server that connects them to [LM Studio](https://lmstudio.ai) so a local model can run them for you.

![Language: C](https://img.shields.io/badge/language-C-blue)
![Platform: Debian](https://img.shields.io/badge/platform-Debian%2FLinux-red)
![MCP](https://img.shields.io/badge/MCP-stdio-green)

- **Fast and tiny.** Plain C, no runtime, no daemon. Each tool is one small binary.
- **Runs on small hardware.** Works with small local models (Qwen3 1.7B / 4B) in LM Studio.
- **One tool, one job.** Every `src/*.c` file does exactly one thing and prints its usage when run without arguments.
- **Safe by design.** Programs are started directly (no shell), USB tools refuse system disks, and destructive actions need confirmation.

---

## What it can do

### Apps
| Tool | Purpose |
|---|---|
| `apt_install` | Install packages |
| `apt_remove` | Remove packages (`--purge` to delete config) |
| `apt_search` | Search packages |
| `apt_upgrade` | Update lists and upgrade the system |
| `deb_install` | Install `.deb` files with dependencies |
| `appimage_install` | Install an AppImage and add it to the app menu |
| `apt_cleanup` | Autoremove unused packages and clear cache |

### Files
| Tool | Purpose |
|---|---|
| `file_copy` | Copy with progress |
| `file_move` | Move or **rename** |
| `file_trash` | **Delete** safely (moves to Trash) |
| `file_find` | Find by name, size or age |
| `file_hash` | MD5 / SHA1 / SHA256 / SHA512 |
| `dir_size` | Folder sizes, largest first |
| `dup_find` | Find duplicate files |
| `archive_extract` | Extract zip, tar.*, 7z, rar |
| `archive_create` | Create zip or tar archives |

### Images
| Tool | Purpose |
|---|---|
| `img_convert` | Convert between png, jpg, webp, … |
| `img_resize` | Resize by size or percent |
| `img_compress` | Reduce file size |
| `img_rotate` | Rotate or flip |
| `img_to_pdf` | Combine images into one PDF |

### ISO files
| Tool | Purpose |
|---|---|
| `iso_download` | Download with resume |
| `iso_verify` | Check against a SHA256 hash or SHA256SUMS file |
| `iso_info` | Show size, type and boot info |
| `iso_mount` / `iso_unmount` | Mount read-only / unmount |
| `iso_extract` | Extract an ISO to a folder |
| `iso_create` | Build an ISO from a folder |

### USB drives
| Tool | Purpose |
|---|---|
| `usb_list` | List USB/removable drives only |
| `usb_partition` | Create MBR or GPT partitions |
| `usb_format` | FAT32, exFAT, NTFS or ext4 |
| `usb_write_iso` | Write a Linux ISO to a drive |
| `usb_verify` | Compare the drive with the ISO |
| `usb_grub_install` | Install GRUB (BIOS + UEFI) |
| `usb_multiboot_init` | Turn a drive into a multi-ISO boot stick |
| `usb_multiboot_add` / `usb_multiboot_remove` | Add, list or remove ISOs on the stick |
| `usb_wipe` | Wipe a drive (quick or full) |
| `usb_backup` | Save a whole drive to an image file |
| `usb_eject` | Sync and safely power off |

> `usb_write_windows` is also included for Windows installer ISOs (UEFI, splits `install.wim` for FAT32).
> Windows ISOs cannot be used with `usb_write_iso` or the multiboot menu.

---

## How it fits together

```
 You: "Show my USB drives"
        │
   LM Studio  (local model, e.g. Qwen3 4B)
        │  MCP over stdio
   mcp_toolkit  ──►  usb_list, usb_write_iso, file_hash, iso_verify, ...
                         (small C programs in /usr/local/bin)
```

`mcp_toolkit` exposes each tool to the model as one function with a single `args` string,
runs the matching program, and returns its output.

---

## Install

Requires a Debian/Ubuntu-based system, `gcc` and `make`. Tested on Debian 13.

```bash
git clone https://github.com/YOUR_USERNAME/LocalAI_toolbox.git
cd LocalAI_toolbox
make deps          # installs rsync, parted, xorriso, grub, imagemagick, ...
make               # builds everything into bin/
sudo make install  # copies the tools to /usr/local/bin
```

Try it:

```bash
usb_list
file_hash -a sha256 ~/Downloads/debian.iso
```

### Optional: root tools without a password prompt

LM Studio cannot type a sudo password. This rule lets only the 17 root-needing toolkit programs run through `sudo` without one:

```bash
sudo make sudoers
```

Skip this if you do not want that. Non-root tools work either way, and LM Studio still asks you to approve every tool call.

---

## Connect to LM Studio

1. In LM Studio open **Developer → Local Server → mcp.json** (or **Program → Install → Edit mcp.json**).
2. Add:

```json
{
  "mcpServers": {
    "toolkit": {
      "command": "/usr/local/bin/mcp_toolkit",
      "env": { "MCP_TOOLS": "usb_*,iso_*,file_*,dir_size,dup_find" }
    }
  }
}
```

3. Save with **Ctrl+S**, open a **new chat**, load a model with tool support, and switch the `toolkit` chip on.
4. Ask in plain language, for example:
   - *"Show my USB drives."*
   - *"Check debian.iso against this SHA256: …"*
   - *"Find files bigger than 500 MB in Downloads."*

**Choosing tools:** `MCP_TOOLS` is a comma-separated allowlist; `usb_*` means a prefix. Leave it out to expose all 40, but small models cope much better with a short list.

**Models:** 1B models usually ignore tools. Use **Qwen3 1.7B or 4B** (add `/no_think` to your message for speed), and a system prompt such as:
*"You have tools for USB drives, ISO files, files and images. When asked for these tasks, call the matching tool. Never explain how to do it manually."*

---

## Safety

- **No shell.** Tools are started with `fork`/`exec`, so file names cannot inject commands.
- **USB guard.** Destructive USB tools refuse any disk that is not USB/removable, or that holds `/`, `/boot`, `/home`, `/usr` or `/var`.
- **Confirmation.** Destructive tools ask you to type `YES`, or need `--yes`.
- **Human approval.** LM Studio shows each tool call and its arguments before it runs. **Read the device name (`/dev/sdX`) before you click Allow.**
- Small models make mistakes. Use a spare USB drive for your first tests.

**Status:** the file, hash, archive, duplicate-finder, ISO create/extract/verify and copy tools, and the USB safety refusals, were tested. The real USB operations (partition, format, write, GRUB, multiboot) are **experimental** and need more testing on real hardware. Use at your own risk and keep backups.

---

## Multiboot USB (many ISOs, one menu)

```bash
usb_list                                   # find your stick, e.g. /dev/sdb
sudo usb_multiboot_init /dev/sdb           # ERASES the drive: FAT32 BOOTMENU + ext4 ISOS
sudo usb_multiboot_add /dev/sdb debian.iso
sudo usb_multiboot_remove /dev/sdb         # lists ISOs; add a file name to remove one
sudo usb_eject /dev/sdb
```

Works with Ubuntu/Mint (casper), Debian live and Arch ISOs.

---

## Optional: `tk` quick launcher

A type-to-filter menu in the terminal (type `usb` and only the USB tools remain).

<details>
<summary>Install <code>tk</code></summary>

```bash
sudo apt install fzf
sudo tee /usr/local/bin/tk >/dev/null <<'EOF'
#!/bin/bash
ROOT=" apt_install apt_remove apt_upgrade apt_cleanup deb_install iso_mount iso_unmount usb_partition usb_format usb_write_iso usb_verify usb_grub_install usb_multiboot_init usb_multiboot_add usb_multiboot_remove usb_wipe usb_backup "
tool=$(ls /usr/local/bin | grep -E '^(apt|deb|appimage|file|dir|dup|archive|img|iso|usb)_' \
       | fzf --prompt='tool> ' --height=50% --reverse --query="$1") || exit
read -e -r -p "$tool args: " line
eval "args=($line)"
if [[ "$ROOT" == *" $tool "* ]]; then exec sudo "/usr/local/bin/$tool" "${args[@]}"
else exec "/usr/local/bin/$tool" "${args[@]}"; fi
EOF
sudo chmod +x /usr/local/bin/tk
```
</details>

For Tab-completion as a vertical list, add this to `~/.inputrc`:

```
set show-all-if-ambiguous on
set completion-display-width 1
```

---

## Extra: mcp-office (database + PDF + DOCX)

`extras/mcp-office.c` is a separate MCP server with a local SQLite notes database and tools that create PDF and Word files.

```bash
sudo apt install libcjson-dev libsqlite3-dev libhpdf-dev libzip-dev
gcc -O2 -Wall -o mcp-office extras/mcp-office.c -lcjson -lsqlite3 -lhpdf -lzip
```

Tools: `db_add`, `db_search`, `make_pdf`, `make_docx`. Set `MCP_OUT_DIR` for the output folder and
`MCP_FONT` (for example DejaVu Sans) to create PDFs with non-Latin text such as Georgian.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| LM Studio log shows `spawn … ENOENT` | The path in `mcp.json` is wrong. Use `/usr/local/bin/mcp_toolkit`. |
| Result says "a password is required" | Run `sudo make sudoers` once, then reload `mcp.json`. |
| Model writes a tutorial instead of calling a tool | Use Qwen3 (not a 1B model), add the system prompt above, and shorten `MCP_TOOLS`. |
| `command not found` inside a tool | Run `make deps` to install the missing program. |
| Long jobs (`usb_write_iso`) time out in chat | Run them in the terminal; use the model for quick tasks. |

---

## Roadmap

Planned, **not implemented yet**:

- Network: Ethernet status, interface up/down
- Hardware: docking-station and charging/battery status
- Camera: take a photo or short video
- Files: `file_create`, a dedicated `file_rename`
- More distro layouts for the multiboot menu

Ideas and pull requests are welcome.

---

## Project layout

```
common.h        shared helpers: safe exec, USB safety checks
multiboot.h     GRUB multi-ISO logic
src/*.c         one file per tool, plus mcp_toolkit.c (the MCP server)
extras/         mcp-office.c
Makefile        make / make deps / make install / make sudoers
```

## Contributing

1. Fork the repo and create a branch.
2. Keep each tool to **one function** in its own `src/<name>.c`.
3. Build with `make` (it must compile without warnings) and open a pull request.

## License

MIT. Add a `LICENSE` file to the repository (GitHub can create one for you when you add a file).
