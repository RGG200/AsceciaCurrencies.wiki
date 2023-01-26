# Description

- I wanted to make this plugin easy to use and easy to make extensions for developers. So i made this API for it. Please leave feedback if you decide to use this API so i can make it better for you and everyone :) !

# Setup

- First download the plugin then put the jar file in your project then when making a class that uses the API write this line of code import me.rgn.ascecia-currencies.CurrenciesAPI.*; Finally write this line of code CurrenciesAPI (insert name here) = new CurrenciesAPI(); and you should be go to go !

# Methods

## Currencies.Create(Player p, String name)
- Creates a currency, name is the name of the currency

## Currencies.Delete(name)
- Deletes a currency.

## Currencies.Deposit(Player p)
- Deposit an amount of ores that the player's holding

## Currencies.Mint(Player p)
- Creates a certain amount of currency.

## Currencies.Pay(Player p, Player Target, String name, String stramount)
- Transfers money from player to player

## Currencies.Remove(Player p, String name)


## Currencies.Add(Player p, String name)

## Currencies.Info(Player p, String name)

## Currencies.List(Player p)

## Currencies.Withdraw(Player p, String name, String stramount)

## Currencies.Wallet(Player p)

## Currencies.get(String name, String path)

## Currencies.set(String name, String path)