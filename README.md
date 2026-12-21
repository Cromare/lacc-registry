# LACC Pack Registry

The gallery index for [LACC](https://github.com/Cromare/lacc)'s installable
packs. Point LACC at the raw `index.json` and every pack here becomes a
one-click install in **Lumi's Gallery**:

```
Settings → registry_url = https://raw.githubusercontent.com/Cromare/lacc-registry/main/index.json
```

## Trust rules (enforced by LACC, not by this repo)

The registry is a delivery truck, never a back door:

1. **Every action is validated on install** exactly like the in-app authoring
   form — bad commands, bad tiers and bad schemas are rejected.
2. **Shared packs are always at least confirm-tier.** An `auto` action in a
   registry pack is upgraded to `confirm` at install. No registry pack can
   ever grant itself no-prompt rights.
3. **Deny-tier is a policy, not a suggestion** — it never executes, and plans
   never contain it.
4. Installed packs are gated like everything else (`core.packs.<slug>` in the
   feature tree) and can be disabled or removed at any time.

## Index format

```json
{
  "registry": 1,
  "packs": [
    {
      "name": "wallpaper-ops",
      "description": "What the pack does.",
      "manifest": { "version": "1.0.0", "author": "you" },
      "actions": [
        {
          "slug": "wall.set",
          "title": "Set wallpaper",
          "description": "Sets the wallpaper to {{path}}.",
          "category": "theme",
          "tier": "confirm",
          "command": "powershell -NoProfile -Command \"...\"",
          "risk_notes": "What changes, and how to undo it.",
          "params_schema": "[{\"name\": \"path\", \"type\": \"path\"}]"
        }
      ]
    }
  ]
}
```

- `tier`: `auto` (read-only) | `confirm` (shows the rendered command first) |
  `deny` (never runs — use it for documentation of forbidden ops).
- `params_schema` (optional): typed params, `string | int | bool | enum | path`
  (`enum` adds `enum_values`). Templates reference params with `{{name}}`.
- `manifest`: `version` + `author` (shown in the Gallery).
- `examples` (optional): 2–3 phrases showing what a user can *say* to use the
  pack ("roll a dice"). Shown in the Gallery — recognition over recall.

## Contributing

Open a PR. Review bar (the Raycast lesson): a pack must do what it says,
declare honest `risk_notes`, and never try to sneak past the permission
pipeline. First-party packs live here too — `power-ops`, `fun-ops`,
`wallpaper-ops` — held to the same rules as everyone else.

Anyone can host their own index: this file format is the whole spec. Point
`registry_url` at any URL serving it.
