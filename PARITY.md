# Parity with Disenchanter `ee580e92`

Upstream: https://github.com/glisco03/disenchanter

| Upstream | Here |
|---|---|
| Items are moved into four slots of the table's screen | The three input slots point at items in your own inventory; they never leave it. No shift-click or drag |
| The book appears in an output slot | It goes straight into the inventory; with no free slot nothing happens |
| Seven catalysts and no catalyst | Same |
| Recipe, hardness 5 with an iron pickaxe, shape, creative tab | Same |
| Sound and lava sparks on use | Same |
| Smoke and enchanting glyphs rise from the table | Smoke only |
| Catalyst text in item tooltips | Shown when the pointer is on a catalyst in the screen, in place of the item tooltip |
| Cloth Config: catalyst on/off and count, allow without | `config/disenchanter.bcfg`, count 0 = off |
| REI catalyst pages | Missing |
| Languages | English, lolcat, Russian, Thai, Chinese; the new lines are English only |

## Better than the original

| Improvement | Proof |
|---|---|
| The screen says why the button is off | upstream `DisenchanterScreen.render` only greys it; its item tooltips name a reason only for a blacklisted item or too few catalysts |
| An enchanted stack is not lost | upstream `Catalyst.transformInput` returns an empty stack for the whole slot |
