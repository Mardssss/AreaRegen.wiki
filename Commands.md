# Commands

Main command:

```text
/arearegen
```

## General Commands

| Command | Description |
| --- | --- |
| `/arearegen reload` | Reloads plugin configuration. |
| `/arearegen wand` | Gives the area selection tool. |
| `/arearegen list-areas` | Lists created areas. |
| `/arearegen load-areas` | Loads areas from storage. |

## Area Commands

| Command | Description |
| --- | --- |
| `/arearegen create <areaName>` | Creates an area from your current selection. |
| `/arearegen edit-selection <areaName>` | Updates an area to your current selection. |
| `/arearegen regen <areaName>` | Manually regenerates an area. |

## Trigger Commands

| Command | Description |
| --- | --- |
| `/arearegen triggers <areaName> list` | Shows active triggers for an area. |
| `/arearegen triggers <areaName> add <trigger>` | Adds a trigger to an area. |
| `/arearegen triggers <areaName> remove <trigger>` | Removes a trigger from an area. |
| `/arearegen triggers <areaName> set <trigger>` | Replaces the area's trigger list with one trigger. |

Example:

```text
/arearegen triggers mine1 add MINING
```

## Timing Commands

| Command | Description |
| --- | --- |
| `/arearegen delay <areaName> <ticks>` | Sets how long to wait before regeneration starts. |
| `/arearegen regen-time <areaName> <ticks>` | Sets the interval between regeneration steps. |

20 ticks is roughly 1 second.

## Material Filter Commands

Use blacklists and whitelists to control which materials regenerate.

| Command | Description |
| --- | --- |
| `/arearegen blacklist <areaName> add <materials>` | Prevents listed materials from regenerating. |
| `/arearegen blacklist <areaName> remove <materials>` | Removes materials from the blacklist. |
| `/arearegen blacklist <areaName> clear` | Clears the blacklist. |
| `/arearegen whitelist <areaName> add <materials>` | Only allows listed materials to regenerate. |
| `/arearegen whitelist <areaName> remove <materials>` | Removes materials from the whitelist. |
| `/arearegen whitelist <areaName> clear` | Clears the whitelist. |
