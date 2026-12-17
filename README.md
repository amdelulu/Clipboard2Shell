# Clipboard2Shell

Command injection PoC for **iNiR** (Quickshell desktop shell) — [GHSA-r8fj-g288-jw7c](https://github.com/snowarch/iNiR/security/advisories/GHSA-r8fj-g288-jw7c)

Copying a maliciously crafted string and viewing clipboard history is enough to execute arbitrary shell commands as the logged-in user. No paste, no click into the entry — the vulnerable code path fires automatically the instant the clipboard history panel renders the entry.

**Affected:** iNiR `< 3.2.0`
**Fixed in:** iNiR `3.2.0`
**Status:** Patched, publicly disclosed. This repo is for educational/research reference.

## Videos

<video controls width="100%">
  <source src="./id.mp4" type="video/mp4" />
</video>

<video controls width="100%">
  <source src="./shell.mp4" type="video/mp4" />
</video>

## Root cause

`StringUtils.qml`'s domain-extraction regex accepts any character except `/`:

```js
function getDomain(url) {
    const match = url.match(/^(?:https?:\/\/)?(?:www\.)?([^\/]+)/);
    return match ? match[1] : null;
}
```

Its output is interpolated unescaped into a `bash -c` string in `Favicon.qml`:

```js
command: ["bash", "-c", `[ -f ${faviconFilePath} ] || curl -sfL --remove-on-error '${root.faviconUrl}' -o '${faviconFilePath}' -H 'User-Agent: ${downloadUserAgent}'`]
```

A single `'` in the extracted "domain" breaks out of the shell's quoting. `Component.onCompleted` fires this the instant the widget renders — no user interaction beyond having the entry visible on screen.

Clipboard history (`ClipboardItem.qml`) renders this widget for any clipboard entry it detects as a URL. The detection requires the whole entry to look like one clean URL (no embedded whitespace) but does **not** filter shell metacharacters.

## PoC payload

Download/Fetch The `clipboard2shell.sh` Script above in the repo.

## Usage

1- Download `clipboard2shell.sh`.

2- `chmod +x clipboard2shell.sh`.

3- `bash clipboard2shell.sh`.

4- Copy Payload Displayed.

5- Trigger ClipBoard History [Win + V]

To reproduce against a real, unpatched (`< 3.2.0`) iNiR install.

## Disclosure timeline

- Reported privately via GitHub Security Advisory draft
- Confirmed and accepted by maintainer within 3 days
- Patched in `3.2.0`
- Advisory published: [GHSA-r8fj-g288-jw7c](https://github.com/snowarch/iNiR/security/advisories/GHSA-r8fj-g288-jw7c)

## Credits

Found and reported by [amdelulu](https://amdelulu.club).

## License

MIT
