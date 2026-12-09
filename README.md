# generate-emoji-data

Generates the emoji list of an emoji picker: the emojis grouped as the picker shows them, with their names and
code points, from [emoji-datasource](https://github.com/iamcal/emoji-data).

## Use

Put a `.emojidata` config in the folder you run it from:

```json
{
    "outputFile": "./src/emojis.ts",
    "maxEmojiVersion": 14,
    "tabSize": 4,
    "printWidth": 120
}
```

| Key | Default | Meaning |
| --- | --- | --- |
| `outputFile` | required | The file to write, relative to the config. |
| `maxEmojiVersion` | `14` | Emojis newer than this Emoji version are left out: Emoji 15.0 has no native glyphs on Windows. |
| `tabSize`, `printWidth` | `4`, `120` | The file is printed as prettier prints it with these options, so it needs no formatting after it. |

Then run:

```bash
npx generate-emoji-data
```

## Output

```ts
export const emojisData = {
    groups: {
        smileys_people: [
            { n: ["grinning", "grinning face"], u: "1f600" },
            ...
        ],
        ...
    },
};
```

- `groups`: `smileys_people`, `animals_nature`, `food_drink`, `travel_places`, `activities`, `objects`, `symbols`, `flags`, in this order.
- `n`: the names of the emoji in lower case, shortest first.
- `u`: the code points, as in emoji-datasource.

## Newer emojis

`emoji-datasource` is pinned in `package.json`. Raise it and publish a new version; then raise `maxEmojiVersion` in
`.emojidata` of the project that wants them.
