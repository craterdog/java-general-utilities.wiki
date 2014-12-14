The _Java General Utilities_ provides both utility classes that just define static functions and classes that can be used to perform common tasks.

#### `NaturalComparator<T>`
This utility class implements the following methods:
 * `int compare(T object1, T object2)`

#### `UniversalHashFunction`
This utility class implements the following methods:
 * `int hashValue(Object object)`

#### `Base02Utils`
This utility class implements the following (static) functions:
 * `String encode(byte[] bytes)`
 * `String encode(byte[] bytes, String indentation)`
 * `byte[] decode(String base02)`

#### `Base16Utils`
This utility class implements the following (static) functions:
 * `String encode(byte[] bytes)`
 * `String encode(byte[] bytes, String indentation)`
 * `byte[] decode(String base16)`

#### `Base32Utils`
This utility class implements the following (static) functions:
 * `String encode(byte[] bytes)`
 * `String encode(byte[] bytes, String indentation)`
 * `byte[] decode(String base32)`

#### `Base64Utils`
This utility class implements the following (static) functions:
 * `String encode(byte[] bytes)`
 * `String encode(byte[] bytes, String indentation)`
 * `byte[] decode(String base64)`

#### `RandomUtils`
This utility class implements the following (static) functions:
 * `int pickRandomInt()`
 * `int pickRandomIndex(int range)`
 * `double pickRandomProbability()`
 * `double pickRandomGaussian()`
 * `byte[] generateRandomBytes(int numberOfBytes)`

#### `ByteUtils`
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
