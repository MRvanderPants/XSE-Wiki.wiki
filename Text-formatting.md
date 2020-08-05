# Tags

### `[player]`

Inserts the players name

# Inline characters

### `\c`
Used to indicate a change in text-colour

### `\h`
Used to insert a special character

### `\n`
Used to indicate following text is placed on a new line

    #org @spk1 = Hello world!\nI'm John Doe.

Would appear as:

    Hello world!
    I'm John Doe

### `\p`
Used to start a new text-box

### `\v`
Used to to recall stored text, like the players name

    msgbox 0x81EC7DE MSG_KEEPOPEN '"Oh, hi, [player]\v\h05!\p[.]Oh, I ..."

# Further references
[XSE Short Codes](https://www.reddit.com/r/PokemonROMhacks/comments/vjgli/xse_codes/)