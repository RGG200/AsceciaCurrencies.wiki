# Description
- This methods allows you to get any variables from the configs

# Usage
HERE'S an example:
- Putting the result in a variable
`String author = CurrenciesConfig.get().getString("oku.author")`

- Checking if a variable exists in the config
`if(CurrenciesConfig.get().contains("oku.author"){
    //Code here
}`