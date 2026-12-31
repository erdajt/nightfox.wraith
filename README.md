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

wraith brings it with [themes.wraith](https://github.com/erdajt/themes.wraith), so `/theme` lists it without this package. for a copy of your own declare it in `init.lua` and choose it in `config.yaml`:

```lua
require("shroud").setup({
	{ "erdajt/nightfox.wraith", config = true, priority = 1000 },
})
```

```yaml
theme: nightfox
```

## colors

the values are those of https://github.com/EdenEast/nightfox.nvim, unchanged. MIT, copyright (c) 2021 james simpson.

## development

format lua with [stylua](https://github.com/JohnnyMorganz/StyLua) 2.6.0 using the repository's [configuration](stylua.toml).

licensed under [gnu gpl v3](LICENSE).
