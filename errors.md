# MoJaro
## Errors
-------------

### Keep your pants on!
- `invalid type : at(line here)` > this means you put a float value where an integer number is, or a number where a string should be.
- `missing semicolon : at(line here)` > this means you forgot a semicolon (statement or block)
- `missing import : [import here]` > this means you used a construct you haven't imported (like os)
- `invalid construct : at(line here) did you mean [correct construct]?` > this means you used a construct for say Linux on a windows installation
- `. has no meaning : at(line here), did you mean '->'?`

(KYPO errors are the simplest to solve)

#### KYPO warnings: 
- `mutable function object : at(line here)` > This isn't an error, it will compile, but mutable function objects can have oddities (because the values can change)
- `orphaned code : at(line here)` > this isn't an error, it will compile, but orphaned code runs immediately, so it's not advisable in many cases.
- `odd exit return : at(line here)` > this isn't an error, it will compile, but doing something like `return -2` can cause confusion, remember MoJaro follows C in that any non zero value following `return` with a semicolon as a suffix is an exit code.

(KYPO warns are simple and more about style or potential edge cases)

------------

### BattleLight Errors:
- `object,function,class,variable,struct,enum was not falloc'd : at(line here)` > this is bad... to say the least
- `object,function,class,variable,struct,enum was not alloc'd : at(line here)` > this is bad... again to say the least
- `null reference error : at(line here)` > null reference errors are caused by an uninitialized or none existant variables, classes, functions, struct or enum being alloc'd or falloc'd
- `invalid memory address : at(line here)` > almost always caused by inapproiate usage of the `memory_fence()` function.
- `Thread Occupied!` > as terse as this error is, it really just means your overloading a thread, calm down unk!
- `Memory_Sharing Invalid Types! : at(line here)` > this error means you tried to share a function with a struct or something to that effect
- `Memory Address could not be resolved!` > this means a memory address is dead, it goes hand in hand with
- `Memory Address is dead and not accessible` > this means you attempted to reference an already dead variable, classe, function, struct or enum
- `Class CANNOT be [reserved keyword here] : at(line here)` > this means you attempted to call a class something like `import` which is not allowed
- `Function CANNOT be [reserved keyword here] : at(line here)` > this means you attempted to call a function something like `import` which is not allowed
- `Struct CANNOT be [reserved keyword here] : at(line here)` > this means you attempted to call a struct something like `import` which is not allowed
- `Enum CANNOT be [reserved keyword here] : at(line here)` > this means you attempted to call an enum something like `import` which is not allowed
- `Variable CANNOT be [reserved keyword here] : at(line here)` > this means you attempted to call a variable something like `import` which is not allowed

----------
