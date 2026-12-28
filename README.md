# Disenchanter (Unofficial Marrow Port)

<!-- pictures -->
<img src="./docs/logo.svg" width="96" align="right" alt="">

![Disenchanter in the game](./docs/cover.webp)

![after](./docs/after.webp)

![table](./docs/table.webp)
<!-- /pictures -->

A table that takes the enchantments off an item and puts them into a book. A catalyst changes what you get.
For vanilla Minecraft `26.4.1`, written in Blood for [Marrow](https://marrowmc.com).

> **Unofficial port:** an independent Marrow port of [Disenchanter](https://github.com/glisco03/disenchanter) by
> glisco (MIT), written new in Blood after the behaviour of the upstream mod. It is not made by, endorsed by, or
> affiliated with the upstream author or Mojang Studios.

Status: builds and passes its tests in the Marrow simulator. Its in-game test, [`tests/e2e/disenchanter.json`](./tests/e2e/disenchanter.json), passes in the real Minecraft 26.4.1.

## Use

Craft it with a black carpet, two blocks of emerald and four crying obsidian. Right-click it, click an enchanted
item, a book and, if you like, a catalyst in your inventory, then press Disenchant. The book with the enchantments
goes into your inventory.

| Catalyst | What you get |
|---|---|
| None | The first enchantment. The item is destroyed |
| Emerald | Two random enchantments. The item is destroyed |
| Diamond | The first and two random ones. The item is destroyed |
| Ender pearl | A random one. The item stays and takes 500 damage |
| Heart of the sea | All, one level lower. The item is destroyed |
| Amethyst shard | The first one. The item stays without any |
| Nether star | All of them. The item stays |
| Experience bottle | All of the highest level. The item is destroyed |

The server options are in `config/disenchanter.bcfg`: `allow_without_catalyst`, and for each catalyst the number of
items one use takes (0 turns it off). Items in the tag `disenchanter:blacklist` cannot be disenchanted.

## Better than the original

- The button says why it is off. The original says so only for some reasons, in item tooltips.
- A stack of enchanted items is refused. The original destroys the whole stack for one book.

See [`PARITY.md`](./PARITY.md) for what differs.

## License

MIT. The code is in [`LICENSE`](./LICENSE). Upstream's files are under [`LICENSE-UPSTREAM`](./LICENSE-UPSTREAM), see
[`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md).
