# Tundra AI Frontmatter Wrangler

Apply the existing frontmatter and tag operations to selected notes.

## Release 3.6.83

Improves signed-out balance handling and preserves useful error details without repeated reports. Local build and tests passed. [Published on GitHub](https://github.com/tutivsoft-com/tool-app-Obsidian-Tundra-Frontmatter-Wrangler/releases/tag/3.6.83) and confirmed in Obsidian Community on 4 December 2026.

## Use

Install or update the plugin through Obsidian Community plugins, enable it, and open its settings. Use **Open frontmatter wrangler** for a note, folder or the entire vault. For several notes, select them in File Explorer and use the Tundra context menu. Operations update note properties and tags, even when only part of the note text is selected.

Connect your account before applying changes. Turn on **Review before applying** to see a preview first. With review off, configured operations can write immediately. To undo the latest batch, use **Rollback** in settings. Notes edited since the batch are skipped.

## Account and billing

Connect your Constance account in plugin settings. If you create an account, confirm the email link and then connect again. Authentication, current offers, free allowance, purchased balance and payment confirmation use the Constance v2 service at https://app.tutivsoft.com.

Current paid names, descriptions, prices, currencies and included units come from the payment provider through Constance. Refresh the displayed offers before buying. If current pricing cannot be verified, buying is unavailable. Only canonical payment fulfillment grants credits. A completed purchase stays saved until the refreshed balance is saved and acknowledged. Pending requests retain their original identity after a retry or restart. Account and Buy credits use separate theme-aware sections with standard Obsidian controls. Balance summaries stay with Account. Purchase progress and elapsed time appear directly below the offers. Automatic checks begin after three seconds, then every five seconds for up to five minutes. Check payment and Cancel current purchase are the only purchase-status actions. Completion requires canonical fulfillment, a saved refreshed balance and acknowledgement of the original purchase. A browser return or timer does not grant credits.

New purchases use Paddle and USD. Existing historical purchases retain their original provider. No payment credentials are bundled in the plugin.

## Privacy and recovery

Account requests send authentication and billing information to Constance. Passwords are not saved. Session credentials and recovery state are kept in local plugin settings. Billing requests do not contain note or image contents. Requested AI actions send the selected input directly to the existing AI service. Basic app usage events use the existing analytics service without note contents. The local diagnostic buffer is separate from automatic startup and plugin error reports sent to Datadog. Reports include the plugin version, platform, error details and recent action names. Credentials are redacted; details from a failed operation can include file paths or content.

Uncertain older billing records are retained and are never replayed as new v2 charges. Connect the original account and contact support if an earlier operation needs recovery.

## Earlier release 3.6.77

Improves desktop frontmatter editing and preserves note bodies and YAML values. [Release on GitHub](https://github.com/tutivsoft-com/tool-app-Obsidian-Tundra-Frontmatter-Wrangler/releases/tag/3.6.77).

## Version 3.6.75

Preserve YAML values and protect frontmatter writes from concurrent edits.

Requires Obsidian 1.5.0 or later. [GitHub releases](https://github.com/tutivsoft-com/tool-app-Obsidian-Tundra-Frontmatter-Wrangler/releases).

## Support

Choose **Open Help** in plugin settings or run **Open documentation**. For a billing problem, retain the original purchase or operation identity and use the account portal. Do not share passwords or session tokens.

In 3.6.83, **Check payment** can say it checked the purchase when the service returned no usable status. Keep the original purchase and retry the check before buying again. See the [offline checks and screenshots](docs/acceptance/2026-12-17-public/TEST_REGISTER.md).
