### Why not just use the apache commons codec classes for base 64 conversion?
The Apache classes are actually used to implement the Base64Utils class. This set of conversion classes implements common formatting across all the different bases.

### Why does the `Base32Utils` class eliminate different characters than other implementations?
Unfortunately, there is no standard set of characters to be used for base 32 formatting. We chose to use all uppercase characters exclusively to make them easier to read, and eliminated the 'E', 'I', 'O', and 'U' characters to reduce confusing 'I' with '1' and 'O' with '0', and the possibility of them spelling real (possibly offensive) words.
