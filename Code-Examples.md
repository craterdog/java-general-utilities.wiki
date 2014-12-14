This page provides simple coding examples for each of the general utilities classes:
 * [Various Utility Classes](#variousutilityclasses)
 * [NaturalComparator](#naturalcomparator)
 * [UniversalHashFunction](#universalhashfunction)

The generated output for each example is also shown.

#### Various Utility Classes
Here is some simple example code using the all of the `*Utils` classes:
```java
    // Generate a random integer
    int integer = RandomUtils.pickRandomInt();
    byte[] bytes = ByteUtils.intToBytes(integer);

    // Print it out using different number bases
    logger.info("The random integer is: {}\n", integer);
    logger.info("Its bytes in base 2 are: {}\n", Base02Utils.encode(bytes));
    logger.info("Its bytes in base 16 are: {}\n", Base16Utils.encode(bytes));
    logger.info("Its bytes in base 32 are: {}\n", Base32Utils.encode(bytes));
    logger.info("Its bytes in base 64 are: {}\n", Base64Utils.encode(bytes));

    // Define a string
    String string =
    "    \"Two roads diverged in a yellow wood,\n" +
    "    And sorry I could not travel both\n" +
    "    And be one traveler, long I stood\n" +
    "    And looked down one as far as I could\n" +
    "    To where it bent in the undergrowth;\"";
    bytes = ByteUtils.stringToBytes(string);
    String indentation = "    ";

    // Print it out using different number bases
    logger.info("The string is:\n{}\n", string);
    logger.info("Its bytes in base 2 are: {}\n", Base02Utils.encode(bytes, indentation));
    logger.info("Its bytes in base 16 are: {}\n", Base16Utils.encode(bytes, indentation));
    logger.info("Its bytes in base 32 are: {}\n", Base32Utils.encode(bytes, indentation));
    logger.info("Its bytes in base 64 are: {}\n", Base64Utils.encode(bytes, indentation));
```

It generates the following output:
```
The random integer is: 1231238836

Its bytes in base 2 are: 01001001011000110011011010110100

Its bytes in base 16 are: 496336B4

Its bytes in base 32 are: 95JLDD0

Its bytes in base 64 are: SWM2tA==

The string is:
    "Two roads diverged in a yellow wood,
    And sorry I could not travel both
    And be one traveler, long I stood
    And looked down one as far as I could
    To where it bent in the undergrowth;"

Its bytes in base 2 are: 
    00100000001000000010000000100000001000100101010001110111011011110010000001110010
    01101111011000010110010001110011001000000110010001101001011101100110010101110010
    01100111011001010110010000100000011010010110111000100000011000010010000001111001
    01100101011011000110110001101111011101110010000001110111011011110110111101100100
    00101100000010100010000000100000001000000010000001000001011011100110010000100000
    01110011011011110111001001110010011110010010000001001001001000000110001101101111
    01110101011011000110010000100000011011100110111101110100001000000111010001110010
    01100001011101100110010101101100001000000110001001101111011101000110100000001010
    00100000001000000010000000100000010000010110111001100100001000000110001001100101
    00100000011011110110111001100101001000000111010001110010011000010111011001100101
    01101100011001010111001000101100001000000110110001101111011011100110011100100000
    01001001001000000111001101110100011011110110111101100100000010100010000000100000
    00100000001000000100000101101110011001000010000001101100011011110110111101101011
    01100101011001000010000001100100011011110111011101101110001000000110111101101110
    01100101001000000110000101110011001000000110011001100001011100100010000001100001
    01110011001000000100100100100000011000110110111101110101011011000110010000001010
    00100000001000000010000000100000010101000110111100100000011101110110100001100101
    01110010011001010010000001101001011101000010000001100010011001010110111001110100
    00100000011010010110111000100000011101000110100001100101001000000111010101101110
    01100100011001010111001001100111011100100110111101110111011101000110100000111011
    00100010

Its bytes in base 16 are: 
    202020202254776F20726F61647320646976657267656420696E20612079656C6C6F7720776F6F64
    2C0A20202020416E6420736F727279204920636F756C64206E6F742074726176656C20626F74680A
    20202020416E64206265206F6E652074726176656C65722C206C6F6E6720492073746F6F640A2020
    2020416E64206C6F6F6B656420646F776E206F6E6520617320666172206173204920636F756C640A
    20202020546F2077686572652069742062656E7420696E2074686520756E64657267726F7774683B
    22

Its bytes in base 32 are: 
    40H20812AJVPY83KDXHP8WS0CJMQCSBKCXKP8839DRH6283SCNP6RVVQ41VPYVV45H520810410PWS10
    FDQQ4WLS414K0RVGFNP6883FDXT20X3KC5V6AV10C9QQ8T0A40H20821DSK20RL541QPWS90FJS62XL5
    DJKQ4B10DJQPWSS094H76X3GDXK0M81040H42VL441P6YVVBCNK20S3GFXQ20VVFCMH62WS0CSHQ4831
    FCH4K833DXTPRS0A40H2082MDWH7FT35F9KK0TBM41J6AVLM41MPW83MD1KK0XBFCJKQ4SVKDXVQ8T1V
    48

Its bytes in base 64 are: 
    ICAgICJUd28gcm9hZHMgZGl2ZXJnZWQgaW4gYSB5ZWxsb3cgd29vZCwKICAgIEFuZCBzb3JyeSBJIGNv
    dWxkIG5vdCB0cmF2ZWwgYm90aAogICAgQW5kIGJlIG9uZSB0cmF2ZWxlciwgbG9uZyBJIHN0b29kCiAg
    ICBBbmQgbG9va2VkIGRvd24gb25lIGFzIGZhciBhcyBJIGNvdWxkCiAgICBUbyB3aGVyZSBpdCBiZW50
    IGluIHRoZSB1bmRlcmdyb3d0aDsi
```

#### NaturalComparator
Here is some simple example code using the `NaturalComparator<T>` class:
```java
    // Compare two booleans
    boolean firstBoolean = true;
    boolean secondBoolean = false;
    logger.info("{} is greater than {}.", firstBoolean, secondBoolean);
    Comparator<Boolean> booleanComparator = new NaturalComparator<>();
    assert booleanComparator.compare(firstBoolean, secondBoolean) > 0;

    // Compare two characters
    char firstCharacter = 'b';
    char secondCharacter = 'a';
    logger.info("'{}' is greater than '{}'.", firstCharacter, secondCharacter);
    Comparator<Character> characterComparator = new NaturalComparator<>();
    assert characterComparator.compare(firstCharacter, secondCharacter) > 0;

    // Compare two numbers
    double firstNumber = Math.PI;
    double secondNumber = Math.E;
    logger.info("{} is greater than {}.", firstNumber, secondNumber);
    Comparator<Number> numberComparator = new NaturalComparator<>();
    assert numberComparator.compare(firstNumber, secondNumber) > 0;

    // Compare two dates
    Date firstDate = new Date(987654321);
    Date secondDate = new Date(123456789);
    logger.info("{} is greater than {}.", firstDate, secondDate);
    Comparator<Date> dateComparator = new NaturalComparator<>();
    assert dateComparator.compare(firstDate, secondDate) > 0;

    // Compare two strings
    String firstString = "This is a string...";
    String secondString = "And this is another string...";
    logger.info("\"{}\" is greater than \"{}\".", firstString, secondString);
    Comparator<String> stringComparator = new NaturalComparator<>();
    assert stringComparator.compare(firstString, secondString) > 0;

    Comparator<Integer[]> arrayComparator = new NaturalComparator<>();
    Integer[] array0 = { };
    Integer[] array1 = {1, 1, 2, 3, 5, 8, 13};
    Integer[] array2 = {0, 1, 1, 2, 3, 5, 8, 13, 21};
    Integer[] array3 = {1, 1, 2, 3, 5, 8};

    // Compare various arrays
    logger.info("{} is equal to {}.", array0, array0);
    assert arrayComparator.compare(array0, array0) == 0;
    logger.info("{} is less than {}.", array0, array1);
    assert arrayComparator.compare(array0, array1) < 0;
    logger.info("{} is equal to {}.", array1, array1);
    assert arrayComparator.compare(array1, array1) == 0;
    logger.info("{} is greater than {}.", array1, array2);
    assert arrayComparator.compare(array1, array2) > 0;
    logger.info("{} is greater than {}.", array1, array3);
    assert arrayComparator.compare(array1, array3) > 0;
```

It generates the following output:
```
true is greater than false.
'b' is greater than 'a'.
3.141592653589793 is greater than 2.718281828459045.
Mon Jan 12 03:20:54 MST 1970 is greater than Fri Jan 02 03:17:36 MST 1970.
"This is a string..." is greater than "And this is another string...".
[] is equal to [].
[] is less than [1, 1, 2, 3, 5, 8, 13].
[1, 1, 2, 3, 5, 8, 13] is equal to [1, 1, 2, 3, 5, 8, 13].
[1, 1, 2, 3, 5, 8, 13] is greater than [0, 1, 1, 2, 3, 5, 8, 13, 21].
[1, 1, 2, 3, 5, 8, 13] is greater than [1, 1, 2, 3, 5, 8].
```

#### UniversalHashFunction
Here is some simple example code using the `UniversalHashFunction` class:
```java
    // Create a new random universal hash function with hash width of 32 bits
    UniversalHashFunction function = new UniversalHashFunction();
    String string = "This is a string that needs hashing...";
    int hashValue = function.hashValue(string);
    logger.info("The 32 bit hash value of \"{}\" is {}.", string, Integer.toBinaryString(hashValue));

    // Create a new random universal hash function with hash width of 13 bits
    function = new UniversalHashFunction(13);
    double pi = Math.PI;
    hashValue = function.hashValue(pi);
    assert Integer.highestOneBit(hashValue) >> 13 == 0;
    logger.info("The 13 bit hash value of {} is {}.", pi, Integer.toBinaryString(hashValue));

    // Create a new random universal hash function with hash width of 8 bits
    function = new UniversalHashFunction(8);
    Date date = new Date();
    hashValue = function.hashValue(date);
    assert Integer.highestOneBit(hashValue) >> 8 == 0;
    logger.info("The 8 bit hash value of {} is {}.", date, Integer.toBinaryString(hashValue));

    // Create a list of random hash values for sequential integers
    function = new UniversalHashFunction(6);
    for (int i = 0; i < 16; i++) {
        hashValue = function.hashValue(i);
        logger.info("The 6 bit hash value of {} is {}.", i, Integer.toBinaryString(hashValue));
    }
```

It generates the following output:
```
The 32 bit hash value of "This is a string that needs hashing..." is 101110100000100010010000100110.
The 13 bit hash value of 3.141592653589793 is 1010100010111.
The 8 bit hash value of Sat Dec 13 16:48:21 MST 2014 is 10001010.
The 6 bit hash value of 0 is 0.
The 6 bit hash value of 1 is 1010.
The 6 bit hash value of 2 is 10100.
The 6 bit hash value of 3 is 11101.
The 6 bit hash value of 4 is 100111.
The 6 bit hash value of 5 is 110001.
The 6 bit hash value of 6 is 111010.
The 6 bit hash value of 7 is 100.
The 6 bit hash value of 8 is 1110.
The 6 bit hash value of 9 is 10111.
The 6 bit hash value of 10 is 100001.
The 6 bit hash value of 11 is 101010.
The 6 bit hash value of 12 is 110100.
The 6 bit hash value of 13 is 111110.
The 6 bit hash value of 14 is 111.
The 6 bit hash value of 15 is 10001.
```
