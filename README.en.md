# Batch Rename for Arke

[简体中文](README.md) · **English**

A Wasm plugin for Arke API v1. Arke renders the rules, inputs, and preview together, using its current theme, backdrop, and scale. The plugin UI supports Simplified Chinese and English.

## Install and use

1. Run the [Arke demo with plugin support](https://github.com/Nyapurasu/Arke-Plugin-Host/releases/tag/v0.11.1-plugins.1). Download `Arke-Batch-Rename.zip` from [Releases](https://github.com/Nyapurasu/Arke-Batch-Rename/releases/tag/v0.4.0) and install it under **Settings → Plugins**. To update, disable the installed version and choose **Update from package**. Review permissions, enable the plugin, and restart if prompted.
2. Select files in one folder on a local drive and open **Batch Rename** from the context menu or toolbar. Choose a rule on the left. The old and new names on the right update as you edit.
3. Check the preview and click **Rename** in the same dialog. Arke applies the current preview and remembers the rule. Review marks for conflicts, invalid names, and unchanged items. Cancelling discards the draft.
4. Check the result in Arke's file-operation progress and use its undo when needed. Extension changes follow Arke's warning setting.

## Rules

| Rule | Behaviour |
| --- | --- |
| Template | Select a variable button to insert it at the caret or replace selected text. For example, `{n:3}_{name}` renames `photo.jpg` to `001_photo.jpg`. Variables include `{name}` for the stem, `{ext}` for the extension with its dot, `{parent}` for the parent folder name, and `{n}` for the number in Arke's selection order. Use `{{` and `}}` for literal braces. Arke appends the extension when the template omits `{ext}`. |
| Numbering | Set a start, step, zero-padding width, and placement before or after the stem or in place of it. A negative step counts down. |
| Prefix and suffix | Add fixed text before or after the stem. |
| Find and replace | Replace the first or all literal text matches. Case-insensitive mode folds ASCII letters. |
| Delete | Remove the first or last N Unicode characters, or all occurrences of a substring. |
| Case | Uppercase, lowercase, or capitalize ASCII letters in the stem. |
| Trim extra whitespace | Trim the stem and collapse repeated whitespace to one space. |

Extensions are preserved by default and can be converted to ASCII lowercase. Only the final dot separates the extension. A name such as `.gitignore` is treated as a stem. `{parent}` is empty for a file at a drive root.

Each batch supports up to 32 files. For very long filenames that exceed the Wasm execution budget, split the selection into smaller batches. The plugin checks conflicts within the selection. Arke checks for other files in the destination folder when you submit. Remove unchanged files from the batch before applying the rule.

## Build the plugin ZIP

Use Rust 1.100 or a compatible newer toolchain. Dependencies are pinned to the [plugin host source tag](https://github.com/Nyapurasu/Arke-Plugin-Host/tree/source-v0.11.1-plugins.1). The script writes `target/Arke-Batch-Rename.zip`, containing the manifest and Wasm module.

```powershell
rustup target add wasm32-unknown-unknown
./package.ps1
cargo test --locked --test wasm
```

The Wasm tests use Arke's Wasmi configuration to check the execution budget, preview revisions, rules, and input boundaries. The host regression suite exercises opening the form and applying its current preview.

See the [complete API v1 reference](https://github.com/Nyapurasu/Arke-Plugin-Host/blob/main/docs/API.md). Distributed under the [AGPL-3.0](LICENSE).
