# Commands

The default command is **/rofloyaltyrewards**, with aliases **/rofow**, **/loyaltyrewards**, **/offlinereward**, **/ow**, **/lr**.

| Commands | Information | Permission |
|---|---|---|
| /rofloyaltyrewards | Shows command usage | - |
| /rofloyaltyrewards gui | Opens the [Reward GUI](https://github.com/RageOfFire/ROF_LoyaltyRewards/wiki/Reward-GUI) | rofow.gui |
| /rofloyaltyrewards reload | Reloads the plugin config | rofow.admin |

# Permissions

| Permissions | Information | Default |
|---|---|---|
| rofow.admin | Allows access to the **reload** command | op |
| rofow.exempt | Excludes the player from every reward type (offline, online, and login) | false |
| rofow.alert | Allows receiving a broadcast message when someone earns a reward | op |
| rofow.gui | Allows opening the Reward GUI with `/rofloyaltyrewards gui` | true |

> **Note:** `rofow.exempt` defaults to `false`. If you're testing rewards and nothing seems to fire, double check no permissions plugin or group is granting `rofow.exempt` to your test account.
