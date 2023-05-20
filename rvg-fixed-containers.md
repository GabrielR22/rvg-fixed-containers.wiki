# Welcome to the rvg-fixed-containers wiki!

This is a work in progress dev for me and I will be deving it while learning.

The git homepage already says a lot about it, so check it out.

**About the containers itself:**\
the **_s** and **_c** letters in the end of the classes signal if they work in a **spare** memory layout or a **continuous** layout.

**Okay, but what that changes?**\
In all cases (atm), classes use std::array for the data storage.

# Vectors:
**spare** 
> Uses more memory ((Type + bool) * size)
> Means that we control the elements by a bool flag in the end of each element.\
> This is better if you insert/remove constantly.\
> Element removal will be just a bool change.\
> Addition will be just finding the first empty element and setting your values.

**continuous** 
> Uses less memory (Type * Size + 4 bytes for a current size variable)
> Means that all elements are followed after each other and we have the spare elements in the end. (if any).\
> Element removal will cause a move of all data after the deleted element.\
> Insertion will be the same as spare.

**both** 
Both support for range loops.
> Iterators have in mind the empty elements on the spare class and will skip those.

# Maps:
**todo**\
**MAPS HAVE A LINEAR FIND/DELETE/ERASE IMPLEMENTATION**

