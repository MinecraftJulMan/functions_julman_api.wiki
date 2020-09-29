# Functions

This is the main API's class.

## Static

### Methods

#### add(name, callback) ([go to source](https://github.com/MinecraftJulMan/functions_julman_api/blob/001d9fa5f5485a449e5b1615abed52400d50cdc1/typings/index.d.ts#L16))

1. Params
    - *name*: **String** -> The name for the function ***(arg0 = String -> the function name)***
    - *callback*: **(arg0: String) => void** -> The code to execute when function called

2. Throws
    - *TypeError*: If the name is alrady use

3. Returns
   - *void*

#### remove(name) ([go to source](https://github.com/MinecraftJulMan/functions_julman_api/blob/001d9fa5f5485a449e5b1615abed52400d50cdc1/typings/index.d.ts#L26))

1. Params
    - *name*: **String** -> The function's name to remove

2. Throws
    - *TypeError*: If the function not exist

3. Returns
    - *(arg0: String) => void*: The function removed

#### execute(name) ([go to source](https://github.com/MinecraftJulMan/functions_julman_api/blob/001d9fa5f5485a449e5b1615abed52400d50cdc1/typings/index.d.ts#L35))

1. Params
    - *name*: **String** -> The function's name to execute

2. Throws
    - *TypeError*: If the function not exist

3. Returns
    - *void*