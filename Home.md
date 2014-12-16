![Java Primitive Types](https://github.com/craterdog/java-primitive-types/blob/master/docs/images/CavePainting.jpg)

### Java Primitive Types
This project contains a set of additional Java primitive type classes. Each class follows the same immutability
conventions that the native Java primitive types support. They also provide a default implementation
of the canonical `Object` class methods.

### Angle Primitive Type
The `Angle` class provides some static methods that implement functions involving
angles. The following functions are supported:

 * invert
 * negate
 * sum
 * difference
 * product
 * quotient
 * sine
 * arcsine
 * cosine
 * arccosine
 * tangent
 * arctangent

### Probability Primitive Type
The `Probability` class provides some static methods that implement functions involving
probabilities. The following functions are supported:

 * coinToss
 * not
 * and
 * sans (equivalent to: a and not b)
 * or
 * xor

### Tag Primitive Type
The `Tag` class provides a way to encapsulate an arbitrary number of random bytes in
a way that can be used as a unique identifier within a certain size space of "things".
The tags are formatted in a way that makes them easy to view.  The following shows
some examples of tags:

    Tag size 0 bytes:
    Tag size 1 bytes: 2R
    Tag size 2 bytes: 5V00
    Tag size 3 bytes: 03V82
    Tag size 4 bytes: PVJ9CR0
    Tag size 5 bytes: WHQGXSY4
    Tag size 6 bytes: S23BSNPK7W
    Tag size 7 bytes: T181GFCBAXFH
    Tag size 8 bytes: 2PP8JYQVZBRG8
    Tag size 9 bytes: LJSDJCVPVSKP1KR
    Tag size 10 bytes: VZAV0H0NR87H1XWF
    Tag size 11 bytes: FC8QDCA2GPA27SDLTW
    Tag size 12 bytes: DP02NM4W1F3B2J8XC5XH
    Tag size 13 bytes: APJVMY7PTXA0DQY9V4HS2
    Tag size 14 bytes: ZVHQFXW1NYDMRK7RHVMA5N0
    Tag size 15 bytes: 2DGHDSYPK1WY1AZPL21G1NPW
    Tag size 16 bytes: 4C6CZVXZRT0YFBGTD9WXZQWT4W
    Tag size 17 bytes: 9T5CAQDTMH0QK2GAA9WV36BLJJCH
    Tag size 18 bytes: 6M83R50BFRDDKQTJN5N4VC5YM16R4
    Tag size 19 bytes: 4Y4PXH78JQ9A0P59XCJSP8D0KN0A93H
    Tag size 20 bytes: 8262KJCK8HRR08G10M5X7HY15X91RTYF
    Tag size 21 bytes: SXZDNTBDNGYYKX03YHTWAAY2AYB4NPVNC0
    Tag size 22 bytes: P0JKL0W6Q71N7RLGR2V3JN5X6W5R33BMCLBH
    Tag size 23 bytes: XGM8H5TN9A1QKFHHFG1HSXM1D7Z036X79W41W
    Tag size 24 bytes: KTASZ0HR4YZ5GSCBCYPGQ3TFJ5R8YRWC1VAHP48
    Tag size 25 bytes: LB4RZMAJ6H1T8M1X3MZGLW1R2XH192FZ1YJTPBR7
    Tag size 26 bytes: XYMKTQFYPVA1D581LKBX9KKFPV4VR1015CBF09Q3D4
    Tag size 27 bytes: A5C2B4LMFNQZF508FGFC44C92YCFT5G0BYB8B5MCJN70
    Tag size 28 bytes: N9HN7PN38N3GD26DMC5H288AQ55VVNBLC9J3GZATPJTJY
    Tag size 29 bytes: GSBT2VRZKHVCC8A50LG5BWCZTA0151Z2PVF3BPJHPQGYKQ0
    Tag size 30 bytes: 6QPDCY5CVJJFLHJWAJ8WRJ800PNYJMV4ZN1NJWT1SCTLYTYP
    Tag size 31 bytes: L0G62RB6DQ8SC02BKY08S1AY35MQ34Z7Q7XFVK7CLP03LPWXN8
    Tag size 32 bytes: AS5RH03BP0ACP5H980J3MQZNPAK6D3L4P4Z2GH20R052HB8NC160

Each tag is formatted as a base 32 ('0'..'9', 'A'..'D', 'F'..'H', 'J'..'N', 'P'..'T', 'V'..'Z')
string representation of the random bytes that define the tag. The bigger the tag the less
likely there will be a collision and the more likely that it will be unique. The following
table captures a range of scope sizes and the number of things within each scope that
can relatively safely be identified with tags without risk of repeated tag values:

Scope      | # Things  | # Bytes | # Bits | # Characters | Total # Tags
---------- | --------- | ------- | ------ | ------------ | -------------
Desk       | 16        | 1       | 8      | 2            | 256
Room       | 256       | 2       | 16     | 4            | 65536
Building   | 65536     | 4       | 32     | 7            | 4.29E+009
City       | 4.29E+009 | 8       | 64     | 13           | 1.84E+019
Globe      | 1.84E+019 | 16      | 128    | 26           | 3.40E+038
Galaxy     | 3.40E+038 | 32      | 256    | 52           | 1.16E+077
Universe   | 1.16E+077 | 64      | 512    | 103          | 1.34E+154
Multiverse | 1.34E+154 | 128     | 1024   | 205          | 1.80E+308

Use this table to chose the size of the tag that fits the scope of your *thing* space.

### Recognition
*Crater Dog Technologies™* would like to recognize and thank the following
companies for their contributions to the development and testing of various
components within this project:

 * *Blackhawk Network* (http://blackhawknetwork.com)

