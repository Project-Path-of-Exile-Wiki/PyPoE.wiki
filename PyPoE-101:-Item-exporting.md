# Preparation
PyPoE supports exporting to wiki directly.

And you need a bot account to mark all edit as bot for reader to identify and filter out. You should create a new account with a name that have the word bot and the username of the main account, and ask wiki admin to mark it as bot user group.

You can generate bot password in your POE special page BotPasswords. Such as https://www.poewiki.net/wiki/Special:BotPasswords.

You can just select the rights you need, such as high volume edit and then create. Or specify an ip range for more security. Or you can just allow the bot to run in any ip, but after you have used the bot, delete the bot password.

# Exporting format
A sample item export command looks like this

`pypoe_exporter wiki items item name "Celestial Necrolord Gloves" -p`

In which the `-p` is the option to print the output in your console

You can replace it with `--write` (or `-wr`) to output the mediawiki code as .txt file. Note that since filename cannot have : in Windows, some text cannot be stored in textfile due to this. Such as all Contract

### For bot exporting

The command is

`pypoe_exporter wiki items item name "Celestial Necrolord Gloves" -w -w-u (username) -w-p (username)@thebotpassword -w-msg helloworld`

In which `-w` (or `--wiki` ) is exporting to the wiki

`-w-u` is the username of the bot account in the wiki

`-w-p` is the place you type password, but in username@password format

`-w-msg` is the place to specify optional msg in the wiki edit summary, after the automatically filled text . Specify the game version for this update for example (don't type helloworld in the real edit)

There are more command . You can view the hander.py in `C:\(you pypoe installation)\cli\exporter\wiki\handler.py`

# The command
In above paragraph already show the use of the command,

`pypoe_exporter wiki items item name "Celestial Necrolord Gloves -p"`

here is other variation:

`pypoe_exporter wiki items item id Metadata/Items/MicrotransactionItemEffects/MicrotransactionCelestialNecrolordGloves -p`

Which export the same item but using the game's internal id. As mentioned in above paragraph, the -p can be replaced with other output option

However, for large scale exporting, editor can specify a rowid range to output:

`pypoe_exporter wiki items item rowid 3000 4000 --write`

Note that in python, 1 1000, means there is 999 files are exported, the 1000th is not.

The rowid varies league by league, as the game dev delete entries or add entries in the game file every leagues

To be doc:

`pypoe_exporter wiki items by_filter`

???

### Prophecy
Prophecy data are stored in different .dat, in pypoe, exporting Prophecy use

`pypoe_exporter wiki items prophecy name "The Warmongers IV" -p`

or

`pypoe_exporter wiki items prophecy id TheWarmongers4 -p`

Note that all prophecy has the same internal metadata id, the "id" in prophecy export, is using the internal use prophecy id

### Map
All maps after War for the Atlas use the same internal meta data id. It is coded to shuffled easily, so that pypoe use this code to export map

`pypoe_exporter wiki items maps map series Expedition --write`

## Footnotes
item with same name
Item with same name can be disambiguated by editing `PyPoE/cli/exporter/wiki/parsers/item.py`

make sure you checked the naming convention before adding new entry

### mediawiki
in wiki, `_` cannot be used in the page name, so that it is automatically wrapped to `~`.

two underscore , and three and four are parsed differently


***
_Credit [@markliu06](https://github.com/markliu06/)_