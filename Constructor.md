# [ItemBuilder](Home) construcors :

* [ItemBuilder](Home)()
  > Default ItemBuilder parameters
    1. _material_ -> AIR
    2. _amount_ -> 1
    3. _data_ -> 0

* [ItemBuilder](Home)(Material material)
  > ItemBuilder call with _material_ initialization and default _amount_ / _data_
    1. _material_ -> material
    2. _amount_ -> 1
    3. _data_ -> 0

* [ItemBuilder](Home)(Material material, int amount)
  > ItemBuilder call with _material_ and _amount_ initialization and default _data_
    1. _material_ -> material
    2. _amount_ -> amount
    3. _data_ -> 0

* [ItemBuilder](Home)(Material material, int amount, int data)
  > ItemBuilder call with _material_, _amount_ and _data_ initialization
    1. _material_ -> material
    2. _amount_ -> amount
    3. _data_ -> data

* [ItemBuilder](Home)(ItemStack itemStack)
  > ItemBuilder call with itemstack initialization
    1. _itemStack_ -> itemStack

* [ItemBuilder](Home)(JSONObject jsonObject)
  > ItemBuilder call with jsonobject (the json object need to have same construction of the toJsonObject method)
    1. _itemStack_ -> [fromString](https://github.com/WarzouMc/ItemBuilder/wiki/Builders#itembuilderfromstringstring-string)(String string).[toItemStack](Builders#itembuildertoitemstack)()