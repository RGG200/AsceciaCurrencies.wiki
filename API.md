# Description

- I wanted to make this plugin easy to use and easy to make extensions for developers. So i made this API for it. Please leave feedback if you decide to use this API so I can make it better for you and everyone :) !

# Setup

## For maven users
`<dependency>
  <groupId>com.github.RGG200</groupId>
  <artefactId>AsceciaCurrencies</artefactId>
<version>main-SNAPSHOT</version>`

## For gradle users:
GroupId: com.github.RGG200
ArtefactId: AsceciaCurrencies
Version: main-SNAPSHOT

## Using
- then when making a class that uses the API write this line of code: ```import me.rgn.asceciacurrencies.CurrenciesAPI.*;```
- Finally write this line of code: ```CurrenciesAPI (insert name here) = new CurrenciesAPI();```
- and you should be go to go !

# Methods

- Disclamer: put (CurrenciesAPI/whatever the name of your instance is). for these methods like this `cAPI.currency.create(p, "oku");`

## For Configs
- the plugin has 3 custom configuration files currenciesConfig, playersConfig and languageConfig. to access them just put `cAPI.configname.setup()` whenever you want to access one.
- for more information about config files and how to use them go to [This link](https://www.spigotmc.org/wiki/config-files/) and do additionnal research.

### currency.add(Player p, String name, double amount);
- Adds a certain amount of currency to a player

### currency.remove(Player p, String name, double amount);
- removes a certain amount of currency to a player

### currency.create(Player p, String name)
- Creates a currency, name is the name of the currency.

### currency.forceDelete(String name, sender s)
- Deletes a currency without asking.

### currency.delete(Player p, String name)
- Deletes a currency if you are the author.

### currency.deposit(Player p,String currencies, double itemamount)
- Deposits an amount of ores that the player's holding into a chosen currency if the player has the permission (by the currency's owner) to do so.

### currency.mint(Player p,String currencies, double amount, double ia);
- Creates a certain amount of currency (requires the player to be holding a certain amount of material) if the player has the permission to do so.

### currency.pay(Player p, Player target, String name, double amount)
- Transfers money from player to player
- Target is the player receiving money.

### currency.payOffline(Player p, OfflinePlayer target, String name, double amount)
- Transfers money from player to player even if target is offline
- Target is the player receiving money.

### currency.remove(Player p, double amount)
- Removes an amount of currency from the player

### currency.rename(Player p, String newName)
- Renames a currency

### currency.info(Player p, String name)
- Shows info to the player about a currency.

### currency.list(Player p)
- Shows a list of all currencies available.

### currency.withdraw(Player p, String name, double amount)
- Withdraws the amount specified times the power of the currency and give ores to the player accordingly.

### currency.top(Boolean all, String name, Player p)
- Shows the balance of the player with every currency.

### currency.wallet(Player p)
- Shows the balance of the player with every currency.

### currency.reloadConfig(sender s)
- Shows the balance of the player with every currency.

### currency.setOrePrice(String ore, sender s)
- sets an ore's price.

### currency.setMintMaterialPrice(String ore, sender s)
- sets an ore's mint value.

### currency.language(String language, sender s)
- sets language.

### team.addTeamMember(CommandSender s, String name)

- Adds team member to currency if the owner has invited them.

### team.inviteMember(CommandSender s, String name)

- requires owner status

### team.kickTeamMember(CommandSender s, String name)

- requires to be the owner of the currency

### team.setTeamMemberPermission(CommandSender s, String name, String Permission, Boolean allowordeny)

- Allows author to set a player's permissions within the owner's currency

### team.leaveTeam(CommandSender s)

- The method makes the sender leave his team (if he is in one)

### team.getTeamMemberPermissions(CommandSender s, String playername)

- Allows to see the player's permission in a team