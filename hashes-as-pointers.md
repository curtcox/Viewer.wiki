Using a hash as an immutable pointer to content is commonly referred to as content addressable storage.
Developers are probably most exposed to this concept via git.
In git, the hashes are always considered pointers to data even though that data usually contains executable code.
This project will try to support allowing the recipient of the pointer to use whatever the thing points to -- whether it is data, state, or executable.