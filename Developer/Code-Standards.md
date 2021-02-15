We shouldn't be overly picky about code standards, but some things should be kept consistent.

---

**MOST IMPORTANT STANDARD**

**Don't change others' code to match your standards.**

If you go around and assimilate all the code, your pull request *will* be closed. However, you may change code which does not follow the standards defined below.

---

# Standards
## Binary and Hexadecimal

Use lowercase digits in hexadecimal.

> `0x5c`, not `0x5C`

Use hexadecimal for numbers that shouldn't be decimal, but use binary for things like bitmaps.

> Good: `#define B_NETHERITE 0x9a`
>
> Bad: `#define B_NETHERITE B10011010`
>
> Good: 
> ```
> const byte netherite_block [] {
> B10000, B00001,
> ...
> ```
> Bad: 
> ```
> const byte netherite_block [] {
> 0x10, 0x01,
> ...
> ```

Only include leading zeros to match with other numbers.

> GOOD: 
> ```
> B100101
> B001110
> ```
> BAD: 
> ```
> B100101
> B1110
> ```

## Naming

Use abbreviations for variable names if you want, but don't make them obfuscated. Also, **don't** prefix variable names with `m_` for member variables, `g_` for global, etcetera.

> Good: `numPigs`
>
> Too Long: `numberOfPigEntities`
>
> Too Short: `nPg`

Use camel case for functions, constants, and variables.

> Good: `spawnDiamonds`
> 
> Okay in function scope, but might be changed later: `spawn_diamonds`
>
> Bad: `Spawndiamonds`

Use lowercaseBeginnings for functions, instances, and variables (or constants). Use UppercaseBeginnings for classes and structs, but not their instances. Use ALL_CAPS_WITH_UNDERSCORES for #defines

## Functions

Add spaces after commas.
> Good: `doSomething(6, 7);`
>
> Bad: `doSomething(6,7);`

Make all parameters `const` (unless, of course, you need them *not* to be).

## `#define`

Defined numbers should always be used, if applicable.
> Good: `block.set(9, 9, B_DIRT);`
>
> Bad: `block.set(9, 9, 0x02);`
>
> Good: `for (int i = 0; i < 3; i++)`
>
> Bad: `for (int i = 0; i < B_COBBLE; i++) //What does "i is less than cobblestone" mean?`
>

# Un-Standards

Where you put the braces doesn't matter.
> ```
> something () {
> ```
> ```
> something ()
> {
> ```

Tabs or spaces doesn't matter. If you use spaces, please use 2.
> Good:
> ```
> doSomething() {
> ->doSomethingElse();
> }
> ```
>
> Good:
> ```
> doSomething() {
>   doSomethingElse();
> }
> ```
>
> Bad:
> ```
> doSomething() {
>         doSomethingElse();
> }
> ```

If you want to align things, you can, but you don't have to.
> ```
> #define E_SHEEP   0x20
> #define E_PIG     0x21
> #define E_CHICKEN 0x22
> #define E_COW     0x23
> ```
> ```
> #define E_SHEEP 0x20
> #define E_PIG 0x21
> #define E_CHICKEN 0x22
> #define E_COW 0x23
> ```

You can put keywords and types in whatever order you want.
> `const static int* something = 5;`
>
> `int* const static something = 5;`

# Fluzzlesnuff's Standards
Since Fluzzlesnuff is the main developer, you will mostly see his personal standards. They are as follows.

Braces on the same line:
```
doSomething () {
```

Brackets right beside the function call:
```
doSomething();
```

Brackets one space away from the function definition:
```
doSomething () {
```

Alignment:
```
#define B_SNDSTN 0x29
#define B_GRAVEL 0x2a
#define B_SAND   0x2b
#define B_WOOD   0x2c
```

Typed tabs, converted to spaces by the Arduino IDE.

`*` for pointer beside the type (`int* pointer;`)