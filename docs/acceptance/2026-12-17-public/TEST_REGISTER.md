# Tundra 3.6.83 offline checks

Tested the public bundle at `474c477990a6fb42cf681167db415684e687848b` on 17 December 2026. Two checks failed on both layouts.

## Checks to repeat after a fix

1. Open settings. Expect one version at the bottom. Both the settings layout and the support helper rendered Version 3.6.83. The signed-out wrangler also showed the version under Account and at the bottom.
2. Start with a linked test account and a saved pending purchase. Choose **Check payment** with a simulated HTTP 503, an empty HTTP 200, an empty JSON object or an empty data object. Each showed "Purchase status checked" without a usable status. Expect a retry message like the one shown for a thrown network error. The pending record stayed intact in all four response tests. This message does not confirm payment.

## Coverage

Node loaded the bundled planner with an isolated host. Rename, remove, add tags, remove tags, replace tag, normalize tags, reorder, format and a supplied AI update preserved the sample body. Duplicate keys, invalid YAML and an unclosed header were marked unsafe. A rename collision with Skip left the note alone.

Headless Chromium ran the plugin and its stylesheet with simulated Obsidian controls, three in-memory Markdown notes and blocked external requests. The widths below approximate desktop and phone layouts. Host styling, file pickers and menus are simulated. These checks do not establish native Obsidian compatibility or verify live accounts, payments, telemetry or AI.

- Tried all ten commands, the ribbon, editor and file menus. Selecting a folder and one of its notes together produced three plans for three notes.
- Exercised simple and advanced settings, all operation choices, conflict and ordering options, AI tiers, normalization rules, Help, diagnostics, account controls and the queue. Clearing a waiting job left the active fixture running.
- A filter with no match raised a notice. Excluding subfolders reduced three matching notes to two. The signed-out apply attempt stopped before writing.
- With a simulated usage reservation, cancelling during the first write changed one note. Rollback restored the original bytes. A separate direct folder run changed three notes. Rollback restored two and preserved the later edit to the third. An edit made after preview also prevented a stale write.

## Screenshots

| Screen | 840 px | 390 px |
| --- | --- | --- |
| Account | [Wide](840-account.jpg) | [Narrow](390-account.jpg) |
| Help | [Wide](840-help.jpg) | [Narrow](390-help.jpg) |
| AI queue | [Wide](840-queue.jpg) | [Narrow](390-queue.jpg) |
| Folder filters | [Wide](840-folder.jpg) | [Narrow](390-folder.jpg) |
| Preview | [Wide](840-preview.jpg) | [Narrow](390-preview.jpg) |
| Paused write | [Wide](840-progress.jpg) | [Narrow](390-progress.jpg) |
| Cancelled batch result | [Wide](840-review.jpg) | [Narrow](390-review.jpg) |
| Operation log | [Wide](840-log.jpg) | [Narrow](390-log.jpg) |
| HTTP 503 | [Wide](840-payment503.jpg) | [Narrow](390-payment503.jpg) |
| Network exception | [Wide](840-payment0.jpg) | [Narrow](390-payment0.jpg) |
