**Nasty** is designed to be as flexible and fluid (i.e. hacky) as JavaScript, yet allow you to write high performance cycle predictable code, and fully utilize every feature of a processor (CPUs and GPUs). Have your cake and eat it too.

Nasty code can be written in 2 modes:
* **strict mode** - Portable mode. Code will run on all targets in the profile.
* **filthy mode** - Target specific mode.

You can freely switch modes by using the `use` keyword, or by creating blocks.

```c++
use strict;

function StrictFunction() {
    printf "this is strict";
}

filthy {
    function FilthyFunction() {
        printf "this is filthy!!!";

        if strict {
            printf "this never happens";
        }

        if arm {
            printf "hey, I'm on ARM";
        }
        else if intel {
            printf "It's an Intel";
        }
    }
};

function BackToStrict() { }
```

Because Nasty is all about righteous hacks, **filthy** mode is the default.

Beyond the mode, Nasty targets fall in to one of 4 profiles:

* **Normal** - Full language. Automatic type is the `flex`
* **Script** - Lightweight language, simplified numeric types (number=real, counter=integer). Targets where string manipulation and function calling is more likely than heavy math. GC conscious. Automatic type is the `flex` 
* **Shader** - No strings, no Header types, no GC. Automatic type is the `real`.
* **Retro** - 8 and 16 bit words, packed, no multiplication and division, no floats, no GC. Automatic type is the `number`.

The **strict** mode of each profile is tailored to what's common between the targets in that group. While snippets of code may be re-usable across profiles, it's best to think of each profile as separate target.

The JavaScript target is a rare example of a target with both a **Normal** and a **Script** profile. Both use AsmJS tricks. **Script** is designed to mirror more how languages like JavaScript and Lua work, so theoretically less boilerplate code should be needed.

## Token Reference
* AZ = upper case letters A to Z
* az = lower case letters a to z
* 09 = numbers 0 to 9
* _ = underscore
* symbol = !%^&|*/+-=<>?
* brace = ()[]{}
* special = .:,
* whitespace = space, tab
* newline = cr, lf
* line end = ;
* unusable = \
* ?? = #$@

## Goals
* No C++ style template operators (i.e. <>).
  * If there is a concept of templating, handle it differently.
  * ```Array{number} MyType;```
* Operators are implicit functions
  * ```a + b;```
  * ```+(a,b);```
  * ```function +(number lhs, number rhs) : number```
* Operators can be complex
  * ```if ( a !! b ) c = a <?> b;```
  * ```for_each( var as 10..20 ) printf(var);```
    * not sure if the range operator should be `..` or `...`
* Operators can be strings
  * ```v = a DOT b;```
  * ```if (true) do_something();```
    * ```function if(null,expression,action)```
* Optional brackets (comma is the grouping/list-making operator)
  * ```printf hello;```
* Advanced Bit Operations
  * Rotate `|>> <<|`
  * Saturate `>>| |<<`
  * Swap `|<>|`
* Be modern, support Shader and Compute GPU programming, yet also support neglected 8bit and 16bit CPUs

## Reserved Words
* ```function``` (also a type)
  * ```f{}``` (void function shorthand)
  * ```f{return "death";}``` (implicit return type)
  * ```f{(number a, number b) return a+b;}``` 
* ```alias``` (similar to typedef and #define, but references a symbol)
  * ```number Intensity = 10; alias b = Intensity;```
* ```if``` (branch)
  * ```true ? a : b``` (expression shorthand)
* ```return```
* ```return_if``` (or maybe ```return if```)
  * ```return_if (true) 0;```
* ```break```
  * ```break 2;``` (break 2 levels, instead of 1)
* ```break_if``` (or maybe ```break if```)
* ```continue```
* ```continue_if``` (or maybe ```continue if```)
  * ```continue_if (a<b);```
* ```do```
* ```while```
* ```for```
* ```for_each``` (or maybe ```for each```)
  * ```for_each (var as "dogs","cats") printf(var+NEWLINE);```
    * does ```each``` become a magic function too? (calls prior function on stack once per item in the ```each``` list?)
    * or is `each` itself the `for_each` command, and for is simply thrown away?
* `clone`
* `require` - specifically require a dependency. Otherwise it's 
* `include` - specifically include a file.
* `embed_binary` - when compiled, embed an external binary file as a `binary`, return a reference.
* `embed_text` - when compiled, embed an external text file as a `string`, return a reference.

## Tokens
* Starts with ```AZaz_```
  * any combination of ```AZaz09_```
  * ends with whitespace, newline, line end, symbol, brace, special
* Starts with ```09``` (numbers)
  * if ```0``` (zero)
    * if ```0x``` or ```0X``` (hex)
      * any combination of ```09afAF``` -- ```0xD3ADBEEF```
    * if ```0o``` or ```0O``` (octal)
      * any combination of ```07``` -- ```0o07724```
    * if ```0q``` or ```0Q``` (quad)
      * any combination of ```03``` -- ```0q03320```
    * if ```0b``` or ```0B``` (binary)
      * any combination of 01 -- ```0b11010010```
    * if ```0f``` or ```0F``` (fixed point)
      * any combination of ```09``` and one `.` -- ```0f1024.5``` (default is half the word size, configurable)
    * if ```0e``` or ```0E``` (scientific notation?)
      * dunno. Maybe some encoding that sets the explicit parts of a float (exponent, fraction)
  * else
    * any combination of ```09``` and one `.` -- ```3.145```
  * ends with ```AZaz``` (sometimes), whitespace, newline, line end, symbol, brace, special (sometimes)
* Starts with ```'```
  * To numbers. Must fit type assigned.
    * ```'a'``` is 97 (0x63)
    * ```'MAGi'``` is 0x6947414D (M A G i: 0x4D,0x74,0x47,0x69 - little endian)
* Starts with ```L'```
  * Little Endian Encoded ```'```
* Starts with ```B'```
  * Big Endian Encoded ```'```
* Starts with ```B"``` (base64)
  * Base64 encoded binary data
* Starts with ```T"``` (time)
  * To number (time since epoch)
  * W3C Time format (subset of the ISO 8601 spec)
* Starts with ```"``` (string)
  * UTF-8 (source code must be in ASCII format. Only strings and comments can contain UTF-8)
* Starts with ```A"``` (string)
  * ASCII encoded string (7bit)
  * Will give error if UTF-8 Symbol is found within body
* Starts with `E"` (string)
  * Extended ASCII encoded string (8bit)
  * Will convert valid UTF-8 Symbols, and give errors if invalid ones
* Single dot (`.`) and Single colon (`:`) are distinct from `..` and `::`
  * Symbol operators can contain both characters
* Comma (`,`) is the grouping operator. 
  * Group scope is constrained to Brackets (`()`)
  * Semicolons (`;`) also end groups.
* Starts with `J"`
  * Inline JSON (converted to native types)
* Starts with `X"`
  * Inline XML (converted to native types)

## Types (maybe)
* `flex` - flexible variable (can change types)
  * when testing type equality, a `flex` could be anything. 0xFFFF typemask?
  * A flex can be asked its type. Type will be at Address-WordSizeInBytes. 
* `null`
* `function`
* `number` - System appropriate signed number type (s32,s64,etc). An alias.
* `counter` - System appropriate unsigned size type (u32,u64,etc). An alias.
* `real` - System appropriate floating point type (f32,f64,etc). An alias.
* `u8, u16, u32, u64, u128, u256` - unsigned integers
* `s8, s16, s32, s64, s128, s256` - signed integers
* `f16, f32, f64, f128` - floating point types
* (NOTE: all the '1' types are aliases for the scalar type)
* `vec1, vec2, vec3, vec4` - float vector (32)
* `vec1d, vec2d, vec3d, vec4d` - double vector (64)
* `vec1i, vec2i, vec3i, vec4i` - signed integer vector (32)
* `vec1s, vec2s, vec3s, vec4s` - signed short vector (16)
* `vec1b, vec2b, vec3b, vec4b` - signed byte vector (8)
* `vec1l, vec2l, vec3l, vec4l` - signed long integer vector (64)
* `vec1ui-vec4ui, vec1us-vec4us, vec1ub-vec4ub, vec1ul-vec4ul` - unsigned
* `mat1, mat2, mat3, mat4` - floating point square matrix (32)
* `mat1d, mat2d, mat3d, mat4d` - floating point square matrix (64)
* `thread`
* `binary` - Raw Binary optimal type
* `file` - a reference to a file
* `directory` - a reference to a directory
* `array, array_aos, array_soa` - Arrays, and how the data is packed (default = aos)
* (NOTE: May need something for bit-planes)
* (NOTE: May want to consider an aoa or sos as an optimization)
* `class, instance` - rigid polymorphic behavior
* `object` - key,value store
* something for HTTP requests and/or URI's.
* something for asynchronous data (internet, but also CDROMs too technically)
* something for data streams (larger data that is partially loaded, and partially thrown away)
* something for views. I.e. subsets of an `array`, parts of a `binary`, etc.

## Flex, Strings, Arrays and Classes
* Each of these types has a header.
* By default, each element of a header is padded to the word boundary. Elements are optional, as in many cases they can be inferred.
  * **InstanceOf** or **Size**, **Type** and **Flags**, **Data**
    * **Data** is the data itself. Pointers point to here.
    * **Type** is the type (aiming for 6 bits, i.e. 0-63)
    * **Flags** are details about a variable (can be larger, but aiming for 2 bits when packed)
    * **Size** if a String, Array, Binary, or Flex
    * **InstanceOf** if an Object. It's a pointer (or jump table entry) to something that represents the class this is an instance of (for polymorphism and RTTI).
  * Practically, you will never have both Size and an InstanceOf pointer.
  * Thus, the header by default is 8 bytes on a 32bit CPU, or 16 bytes on a 64bit CPU.
* In `packed` mode, the data is packed together.
  * **Type** and **Flags* take up 8 bits together
  * **Size** or **InstanceOf** takes up the remaining space (24 bits, 56 bits, 8 or 16 bits depending on needs). This does mean the max size is now smaller. And if there's not enough address space, InstanecOf will use the jump-table entry instead of a direct pointer.
  * Packed mode is only available when Compiled (ignored otherwise)
  * Packed is a **flag** set internally on every variable (bit 7), to know how to read the header.
* The Jump Table
  * Used primarily by packed mode
  * An array of pointers to all parent classes.
  * On targets without pointers, it's an array of references
  * One extra lookup to figure out whether a packed variable is of a certain type.
  * Every class takes up (minimum) 1 word of space.
    * i.e. A pointer to the parent class. 0 (null) if they have no parent.
  * Each entry in the jump table will be unique.