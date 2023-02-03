# Description
- This methods allows you to get any variables and keys from the configs

# Usages:

- Putting the result in a variable
`String author = CurrenciesConfig.get().getString("oku.author")`

- Checking if a variable exists in the config
`if(CurrenciesConfig.get().contains("oku.author"){//Code here}`

- Checking every single parent key for something
```
for(String cu : CurrenciesConfig.get().getKeys(false){
 
   if(CurrenciesConfig.get().contains(cu + ".author")){
//code here
   }
}
```

- Checking for every single key for something 
```
for(String au : CurrenciesConfig.get().getKeys(true){

   String author = CurrenciesConfig.get().getString(au);

   if(author.equals("RGn2"){

   }
}
```