# Description

- I wanted to make this plugin easy to use and easy to make extensions for developers. So i made this API for it. Please leave feedback if you decide to use this API so i can make it better for you and everyone :) !

# Setup

- First download the plugin then put the jar file in your project.
- then when making a class that uses the API write this line of code: ```import me.rgn.asceciacurrencies.CurrenciesAPI.*;```
- Finally write this line of code: ```CurrenciesAPI (insert name here) = new CurrenciesAPI();```
- and you should be go to go !

# Methods

- Disclamer: put (CurrenciesAPI/whatever the name of your istance is). for these methods like this `cAPI.currency.create(p, "oku");`

### currenciesConfig.get().getDouble(String path)

- Allows to get a Double value from the config

### currenciesConfig.get().getString(String path)

- Allows to get a String from the config

### currenciesConfig.get().getInt(String path)

- Allows to get an Int from the config

### playersConfig.get().getDouble/getInt/getString/getBoolean(String path)

- Allows to get a value from the config

### currency.Create(Player p, String name)
- Creates a currency, name is the name of the currency.

### CurrenciesMethods.Delete(name)
- Deletes a currency.

### currency.Deposit(Player p)
- Deposit an amount of ores that the player's holding.

### currency.Mint(Player p)
- Creates a certain amount of currency.

### currency.Pay(Player p, Player Target, String name, String stramount)
- Transfers money from player to player
- Target is the player receiving money.

### currency.Remove(Player p, String stramount)
- Removes an amount of currency from the player
- stramount is the amount just put it in a string.

### currency.Add(Player p, String stramount)
- Gives an amount of currency to the player.

### currency.Info(Player p, String name)
- Shows info to the player about a currency.

### currency.List(Player p)
- Shows a list of all currencies available.

### currency.Withdraw(Player p, String name, String stramount)
- Withdraws the amount specified times the power of the currency of iron nuggets.

### currency.Wallet(Player p)
- Shows the balance of the player with every currency.