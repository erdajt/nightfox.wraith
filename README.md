# nightfox

nightfox for [wraith](https://github.com/erdajt/wraith).

| theme | |
| --- | --- |
| `nightfox` | dark |
| `nordfox` | nord |
| `carbonfox` | black |
| `duskfox` | violet |
| `terafox` | green |
| `dayfox` | light |
| `dawnfox` | light, warm |

## use it

the configuration wraith starts with has this line. add it to the list in your own `require("shroud").setup`, or run `/shroud add erdajt/nightfox.wraith`:

```lua
{ "erdajt/nightfox.wraith" }
```

`/theme nightfox` uses it. every theme is one file in `colors`, and a start reads only the one in use.

## colors

the values are those of https://github.com/EdenEast/nightfox.nvim, unchanged. MIT, copyright (c) 2021 james simpson.

## development

format lua with [stylua](https://github.com/JohnnyMorganz/StyLua) 2.6.0 using the repository's [configuration](stylua.toml).

licensed under [gnu gpl v3](LICENSE).
