## Definition of a matching decompilation
A matching decompilation means that the code can be recompiled to match the original executable byte for byte. Matching decompilations have the benefits to prevent bugs to be introduced in the decompilation process.

## Some drawbacks of matching decompilations
### Need to use the original toolchain/compilers
While it is not hard to find the original PSX toolchain, the specific compiler version used for a given game can be hard/impossible to locate. It is also not guaranteed that the same compiler was used for the whole game.
This option might not be available on more rare/obscure system where the compiler/toolchains were never released.

### Limit language options
A matching decompilation must be done using the original programming language of the time, here probably C89, as it is the only likely way to produce code that would be matching in any ways. This severely limits the options.

### They only guarantee that the generated compiled code matches
You can easily write code that will generate matches, but rely on undefined behaviors that could lead to issues down the road. A typical example would be something like this:
```
void func_80085C08(s32* arg0) {
    *arg0 = D_80200060;
    D_80200060 = arg0;
}
```
The code above would be matching the original assembly, but is fundamentally "wrong" when you consider that the intended code was a linked list:
```
void push(struct Element * elem) {
  elem->link = head;
  head = elem;
}
```
This might work fine when ported to a different architecture, but rely heavily on undefined behaviors and memory layouts.

### Impacting code legibility
Making code match sometimes means impacting code legibility by adding awkward piece of code whose only purpose is to produce matching code. A typical example is to add 
```
asm("");
```
in the middle of function to just prevent the compiler from filling the instruction delay slot, just to make the code matching.

### Time consuming
A decompilation project is already a long and complex process, adding an extra layer of complication by forcing each individual function to be matching the original compiled code is a huge extra time consuming task.

### No portability
The code still only compile for the original platform, extra steps must be made to make the code ported to other platform. This is usually only doable after the matching decomplation has been completed, cleaned, and made shiftable.

## An alternative
Instead this project opted for a non-matching decompilation, freeing itself from some of those constraints:
* No limit on the toolchain, code compiles with MSVC, Clang or other modern compilers
* Code was written with type-safety in mind from the start, and prevents out of bound access by using bounded container. The code also compile with Asan (address sanitizer) to catch other memory issues.
* The code here can run on Windows/Linux with different graphic api even while the decompilation isn't fully completed. Mac hasn't specifically been tested, but isn't expected to be a huge lift.

Now, it is easier to introduce bugs and divergence of behavior in this type of non-matching decompilation, as there is no safety net that compare the generated code to the original. For that reason, a [validation system](https://github.com/yaz0r/Noah/wiki/Validation-system) was developed to catch those divergences and bugs.