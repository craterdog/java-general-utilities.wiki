The _Java General Utilities_ provides both utility classes that just define static functions and classes that can be used to perform common tasks.

#### `NaturalComparator<T>`
The `NaturalComparator<T>` class can be used to compare any two objects of the same type. It uses the objects' `compareTo(T object)` method if one exists, otherwise it compares the string versions of the two objects.

This utility class implements the following methods:
 * `int compare(T object1, T object2)`

#### `UniversalHashFunction`
The `UniversalHashFunction` class supports the generation of a general hash function based on random seeds or pre-specified seeds. The algorithm uses the approach defined by Martin Dietzfelbinger in his paper "A Reliable Randomized Algorithm for the Closest-Pair Problem".

This utility class implements the following methods:
 * `int hashValue(Object object)`

#### `Base02Utils`
The `Base02Utils` class provides static methods for encoding byte arrays into base 2 strings and decoding base 2 strings containing arbitrary white space into their corresponding byte array. All encoded strings are formatted into 80 character lines, each prepended with an arbitrary amount of white space. For example, a random 20 byte array might have the following base 2 output:

        00100001011100100100011000011010111100001000010111110010100110110010101000110101
        01000011101101110010000010001000010110000011110111001101000010001011100011010011

This utility class implements the following (static) functions:
 * `String encode(byte[] bytes)`
 * `String encode(byte[] bytes, String indentation)`
 * `byte[] decode(String base02)`

#### `Base16Utils`
Similarly, the `Base16Utils` class provides static methods for encoding byte arrays into base 16 strings and decoding base 16 strings containing arbitrary white space into their corresponding byte array. All encoded strings are formatted into 80 character lines, each prepended with an arbitrary amount of white space. For example, a random 120 byte array might have the following base 16 output:

        E9EAEAF429E9C27C42D637EB438EDF65CB53FACBC659CAA19655CB7115CF9ED520131598527B03C6
        90B14E975D733EA042751755C686DF0081C6F26C57E43E905D1CCD96ACEFFD1CE437867B53FE31DC
        89202ADD79F5393BD2882ADEE2B86FC99629C152C4E3F1B111CDF34FFBF6A7E529CA612265B91832

This utility class implements the following (static) functions:
 * `String encode(byte[] bytes)`
 * `String encode(byte[] bytes, String indentation)`
 * `byte[] decode(String base16)`

#### `Base32Utils`
Similarly, the `Base32Utils` class provides static methods for encoding byte arrays into base 32 ('0'..'9', 'A'..'D', 'F'..'H', 'J'..'N', 'P'..'T', 'V'..'Z') strings and decoding base 32 strings containing arbitrary white space into their corresponding byte array. All encoded strings are formatted into 80 character lines, each prepended with an arbitrary amount of white space. For example, a random 200 byte array might have the following base 32 output:

        3S6CGCCVGVRS30AY24SS04NWLZF688VB1W9X79Q5YVMXTT01BMHDSLV94XK9BQC6AM4J6CFFNNAT42GD
        VTJ3ZHD2A1VTK1HMDGPSBNA3WMR00J8TARZ52YWQBJQVCK2QJT22RRZNK6QWHNSL86HFYVJFMAH7MB2Y
        GW495HSG3TCT5HT7GTHC27LRZ5TPRAWDD0MGX884V9DGAXQCGXKFSHFPMP25DCNL0PR9CXF5QN2K3V3V
        8Y7PBYYQXWMK5HRVM8HYXANXZQJ6XQ6AFQLXARSGTNR8HXA84C65W32MSRMXAX5ZRSGYNDS0MBA0XSAY

Note, this base 32 character encoding eliminates the vowels 'E', 'I', 'O', and 'U' to avoid confusion with '1' and '0' and to avoid spelling (possibly offensive) words.

This utility class implements the following (static) functions:
 * `String encode(byte[] bytes)`
 * `String encode(byte[] bytes, String indentation)`
 * `byte[] decode(String base32)`

#### `Base64Utils`
And finally, the `Base64Utils` class provides static methods for encoding byte arrays into standard base 64 ('0'..'9', 'a'..'z', 'A'..'Z', '+', '/') strings and decoding base 64 strings containing arbitrary white space into their corresponding byte array. All encoded strings are formatted into 80 character lines, each prepended with an arbitrary amount of white space. For example, a random 360 byte array might have the following base 64 output:

        SZm6+QD0gVl21T9ocqqIjL5lTE38pmU6Zm06rzMG5fJIxSemYoPUtSgKf1FVqD3WD4aWhfgHpn2aSYmI
        8jq3OpMFrB+MQ73o4Pabx7fhE2GvGLzcgxJ8tQx9uDyq7Vy2deSqEXKOO3ONFq1RSSPCnQMKn8rjVJMu
        sbOHs4RD7RrD6qv9m68S2H5/QCECKH0ghMxUmBCiJ9O6L3lK/laFJr9xUzwxiKWt8JKTAM/u6azvJ6aX
        r37k90nkf41u9y+iq2LejSn0qRcP4/ywIIOcD6D6jSwyEvyiqn6+TNY4irgsoa5cN7ysob73hOsHnrUU
        MtMZR78FNMYy9JxMfwBkwHtQXoNnF/VLA5eOR+K6o2QOnqReU1cIz72KtPlmMxF5W0Z6mW2w52EuGkzQ
        Xms9xGP6atYs7NzVI5SZ57oZFskYwt7hTrGQa5ffiD/brQGcIc06svEUSRsMa3V8N78icFsyV3IxaSFH

This utility class implements the following (static) functions:
 * `String encode(byte[] bytes)`
 * `String encode(byte[] bytes, String indentation)`
 * `byte[] decode(String base64)`

#### `RandomUtils`
The `RandomUtils` class provides some simple static methods that generate cryptographically secure random numbers for specific purposes. The following types of random numbers can be generated:

 * a random integer (int)
 * a random index in a range [0..n)
 * a random probability [0.0..1.0)
 * a random gaussian with mean of 0.0 and standard deviation of 1.0
 * a byte array initialized with random byte values

This utility class implements the following (static) functions:
 * `int pickRandomInt()`
 * `int pickRandomIndex(int range)`
 * `double pickRandomProbability()`
 * `double pickRandomGaussian()`
 * `byte[] generateRandomBytes(int numberOfBytes)`

The class also exposes a public static attribute `generator` of type `SecureRandom` which can be used by other projects so that they don't need to incur the overhead of initializing their own secure random number generator (which takes some time to initialize).

#### `ByteUtils`
The `java.lang.reflect.Array` class provides nice methods for storing Java primitive types into a byte array and reading them back out.  But the methods are not as flexible as they might be and they don't handle non-primitive types like `String`, `BigInteger`, and `BigDecimal`. The `ByteUtils` class addresses some of these short-comings and provides a consistent interface for all types. This class handles the following type conversions to an from byte arrays:

 * `boolean`
 * `short`
 * `int`
 * `long`
 * `double`
 * `BigInteger`
 * `BigDecimal`
 * `String`

This utility class implements the following (static) functions:
 * `byte[] booleanToBytes(boolean b)`
 * `int booleanToBytes(boolean b, byte[] buffer)`
 * `int booleanToBytes(boolean b, byte[] buffer, int index)`
 * `boolean bytesToBoolean(byte[] buffer)`
 * `boolean bytesToBoolean(byte[] buffer, int index)`
 * `byte[] shortToBytes(short s)`
 * `int shortToBytes(short s, byte[] buffer)`
 * `int shortToBytes(short s, byte[] buffer, int index)`
 * `short bytesToShort(byte[] buffer)`
 * `short bytesToShort(byte[] buffer, int index)`
 * `byte[] intToBytes(int i)`
 * `int intToBytes(int i, byte[] buffer)`
 * `int intToBytes(int i, byte[] buffer, int index)`
 * `int bytesToInt(byte[] buffer)`
 * `int bytesToInt(byte[] buffer, int index)`
 * `byte[] longToBytes(long l)`
 * `int longToBytes(long l, byte[] buffer)`
 * `int longToBytes(long l, byte[] buffer, int index)`
 * `long bytesToLong(byte[] buffer)`
 * `long bytesToLong(byte[] buffer, int index)`
 * `byte[] bigIntegerToBytes(BigInteger integer)`
 * `int bigIntegerToBytes(BigInteger integer, byte[] buffer)`
 * `int bigIntegerToBytes(BigInteger integer, byte[] buffer, int index)`
 * `BigInteger bytesToBigInteger(byte[] buffer)`
 * `BigInteger bytesToBigInteger(byte[] buffer, int index)`
 * `byte[] doubleToBytes(double d)`
 * `int doubleToBytes(double d, byte[] buffer)`
 * `int doubleToBytes(double s, byte[] buffer, int index)`
 * `double bytesToDouble(byte[] buffer)`
 * `double bytesToDouble(byte[] buffer, int index)`
 * `byte[] bigDecimalToBytes(BigDecimal decimal)`
 * `int bigDecimalToBytes(BigDecimal decimal, byte[] buffer)`
 * `int bigDecimalToBytes(BigDecimal decimal, byte[] buffer, int index)`
 * `BigDecimal bytesToBigDecimal(byte[] buffer)`
 * `BigDecimal bytesToBigDecimal(byte[] buffer, int index)`
 * `byte[] stringToBytes(String string)`
 * `int stringToBytes(String string, byte[] buffer)`
 * `int stringToBytes(String string, byte[] buffer, int index)`
 * `String bytesToString(byte[] buffer)`
 * `String bytesToString(byte[] buffer, int index, int length)`
 * `int byteToUnsigned(byte b)`
 * `int hashCode(byte[] bytes)`
 * `byte[] copy(byte[] bytes)`
 * `boolean equals(byte[] first, byte[] second)`
 * `int compare(byte[] first, byte[] second)`
