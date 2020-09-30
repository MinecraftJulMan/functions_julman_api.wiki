# Functions

This is the main API's class.

## Doc versions
**latest**

## Index
- [Not Static](https://github.com/MinecraftJulMan/functions_julman_api/wiki/Functions#not-static)
- [Static](https://github.com/MinecraftJulMan/functions_julman_api/wiki/Functions#static)

## Not Static

### Methods

#### add(name, callback) ([go to source](https://github.com/MinecraftJulMan/functions_julman_api/blob/master/typings/index.d.ts#L24))

1. Params
    - *name*: **String** -> The name for the function ***(arg0 = String -> the function name)***
    - *callback*: **(arg0: String) => void** -> The code to execute when function called

2. Throws
    - *TypeError*: If the name is alrady use

3. Returns
   - *void*

#### remove(name) ([go to source](https://github.com/MinecraftJulMan/functions_julman_api/blob/master/typings/index.d.ts#L35))

1. Params
    - *name*: **String** -> The function's name to remove

2. Throws
    - *TypeError*: If the function not exist

3. Returns
    - *(arg0: String) => void*: The function removed

#### execute(name) ([go to source](https://github.com/MinecraftJulMan/functions_julman_api/blob/master/typings/index.d.ts#L45))

1. Params
    - *name*: **String** -> The function's name to execute

2. Throws
    - *TypeError*: If the function not exist

3. Returns
    - *void*

#### clear() ([go to source](https://github.com/MinecraftJulMan/functions_julman_api/blob/master/typings/index.d.ts#L53))

1. Params
    - *Nothing*

2. Throws
    - *Nothing*

3. Returns
    - *void*

#### replace(name, new_callback) ([go to source](https://github.com/MinecraftJulMan/functions_julman_api/blob/master/typings/index.d.ts#L74))

1. Params
    - *name*: **String** -> The function name to edit
    - *new_callback*: **(arg0: String) => void** -> The new function's code

2. Throws
    - *TypeError*: If the name is alrady use

3. Returns
    - *(arg0: String) => void*: The old function's code

## Static

### Methods

#### instance() ([go to source](https://github.com/MinecraftJulMan/functions_julman_api/blob/master/typings/index.d.ts#L62))

1. Params
    - *Nothing*

2. Throws
    - *Nothing*

3. Returns
    - *[Functions](https://github.com/MinecraftJulMan/functions_julman_api/wiki/Functions)*