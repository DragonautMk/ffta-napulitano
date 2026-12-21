# Napulitano

A demo mod for FFTA DE-ReBuild that adds **Neapolitan as a sixth language**. It shows how a mod adds a language of its own,
and it is meant to be fun to try, not a full translation.

**It needs the [FFTA DE-ReBuild](https://github.com/DragonautMk/FFTA-DE-ReBuild/releases) release after 1.4.0**, which is not out
yet. 1.4.0 skips it and asks for an update of the game.

## What you see

At the first start, the language chooser has a sixth row: the yellow and red flag of Naples and **Napulitano**. Choose it.

| Original (Italian) | Napulitano |
|---|---|
| Attacca | Mena |
| Muovi | Muòvete |
| Compra / Vendi | Accatta / Vinne |
| Negozio / Taverna | Puteca / Cantina |
| Pozione / Granpozione | Cafè / Cafè doppio |
| Etere / Elisir | Limoncello / Babà |
| Antidoto / Dolce Bacio | Curniciello / Sfugliatella |

The first lines of the snowball fight at the start of a new game are in Neapolitan too ("Lassalo stà. Tanto nun dice niente.").
Everything else, and every picture, is in Italian, the language it starts from.

## Install

Open **System > Mods** in the game and add this link. Then restart.

```text
https://github.com/DragonautMk/ffta-napulitano
```

Saves keep the language. You need your own European copy of the game.

## Make your own language

Everything is in `text/nap/`:

- `language.json`: the name and the language of the game it starts from (`"like": "it"`).
- `language.png`, 48 x 32: the flag at the top left, 32 x 16, and the name below it, 48 x 16, in the colors of the chooser.
- The text, in the same files and numbers as the five languages of the game: `strings/menu_labels.json`, `strings/names.json`,
  `dialogue/bank_00.json`.

Copy the folder with another code, such as `text/sc/` for Sicilian, and change what you want. The
[guide](https://github.com/DragonautMk/FFTA-DE-ReBuild/blob/main/docs/asset_pack.md#new-languages) has the details.
Several mods can each add a language.

## License

[MIT](LICENSE). It covers the files of this mod, not Final Fantasy Tactics Advance, which belongs to Square Enix.
