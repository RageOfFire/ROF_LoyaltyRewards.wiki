# Reward GUI

The Reward GUI shows every configured reward - offline, online, and login - together with its **live status** for the viewing player.

### Opening it

* Automatically, a moment after a player joins, **if** they have at least one claimable offline reward waiting.
* Manually, anytime, with `/rofloyaltyrewards gui` (permission: `rofow.gui`, default: everyone).

### Item states

| Appearance | Meaning |
|---|---|
| Green, clickable chest | An offline reward that's ready - click to claim it. |
| Green clock ("Granted automatically") | An online or login reward that's currently eligible and will fire on its own. |
| Gray barrier with a countdown | Not eligible yet - shows time remaining. |
| Yellow clock with a countdown | Already claimed - shows time until it can be claimed again. |
| Red barrier | You don't have the permission required for this reward. |

Only offline rewards are click-to-claim - online and login rewards grant themselves automatically, so they're shown for visibility/progress tracking rather than interaction.

### Configuration

```yml
gui:
  title: '&8Loyalty Rewards'
  auto-open-on-join: true
```

* `title` - the GUI's title bar text (colour codes supported).
* `auto-open-on-join` - if `true` (default), the GUI opens automatically for a returning player with a claimable offline reward, and they click to collect it. If `false`, eligible offline rewards are instead granted automatically on join with no GUI shown at all.
