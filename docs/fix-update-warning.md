# Fix update warning

Branch: fix-update-warning
Base: master
Card: https://trello.com/c/Jvko10sh

## Triage

**Task:** Stop the "Important! An upcoming version of the JWT Auth plugin contains major new features..." notice from coming back in the WordPress dashboard after a user has dismissed it. It was added ahead of the version 3 release; the plugin is now at 3.0.2.

**Type:** Bug fix.

**Risk:** Not risky. It concerns one admin-only notice, not the authentication code.

**Environment for later stages:** `vps`. The work is plugin code only and needs none of the owner's accounts or cloud resources.

**Next stage:** `analysis`.

**Where to look:** `display_future_update_warning()` and the constructor in `class-update.php`, which use the `PAnD` dismissible-notices library installed through Composer.

**Follow-ups:** None from the card.

## Questions for analysis

- Why does the notice come back after it is dismissed?
- Is the notice still needed at all, now that version 3 has been released?
- If it goes, is anything else still using the `PAnD` library?
- Should the separate 2.x to 3.x message on the Plugins screen (`display_update_warnings()`) stay as it is?
- Does the fix need a version bump and changelog entry on this branch, or is that done at release?
- `.distignore` does not exclude `docs/`, so would this document ship in the WordPress.org release, and how should that be prevented?
