
Roll no 12:




Java.util. Scanner:
Java.util. Scanner class is a simple text Scanner which can parse primitive types and strings using regular expression.The scanner class are a class in java.util which allows the user to read values of various types. Some important points about scanner:
	A scanner breaks its input in to tokens using a delimiter pattern which by default matches white space.
	A scanning operation may block waiting for input.
	A scanning operation may block waiting for input.
A scanner is not safe for multithreaded use without external synchronization.
There are two constructors that are particularly useful: one takes an input stream object as a parameter and the other takes a FileReader object as a parameter.
Scanner in = new scanner (System.in); \\input stream
Scanner inFile = new scanner (new Filereader(“myfile”));
Following are some classes of java.util:
•	Java.applet
•	Java.awt
•	Java.beans
•	Java.lang
•	Java. math
•	Java.net
•	Java.sql
•	Java.text
•	Java.lang.string
Java.lang.string:
The java.lang.String class represents character strings. All string literals in Java programs, such as "abc", are implemented as instances of this class. Strings are constant, their values cannot be changed after they are created.
Different methods of the scanner class to get different types of input:
Class declaration:
Public final class string
Extends object
Implements serializeable,compareable<string> charsequence
Following are the class constructors:
1.	String()
2.	String(byte[]bytes)
3.	String(byte[]bytes, Charset charset)
4.	String(byte[] bytes,int offset, int length)
5.	String(byte[] bytes,int offset,int length,Charset charset)
6.	String(byte[] bytes,int offset,int length,String CharsetName)
7.	String(byte[] bytes,String CharsetName)
8.	String(char[] value)
9.	String(char[] value,int offset,int count)
10.	String(String original)

•	Read a byte_nextByte()
•	Read a short_nextShort()
•	Read an Int_nextInt()
•	Read a Long_nextLong()
•	Read a float_nextFloat()
•	Read a Double_nextDouble()
•	Read a Boolean_nextBoolean()
•	Read a complete Line_nextLine()
•	Read a Word_next()
 Garbage Collector:
In java garbage means unreferenced objects.Garbage collection is the process of recycling the runtime unused memory automatically.In other words it is the way to destroy the unused objects . But in java it is done automatically, so java provides better memory management.
It makes java memory efficient  , become garbage collector removes the unreferenced objects from heap memory.
It is automatically done by the garbage collector (A part of JVM) so, we don’t need to make extra efforts.

