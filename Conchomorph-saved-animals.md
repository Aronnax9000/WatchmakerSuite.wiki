The latest version of [[Snailmaker]] saves [[conchomorphs|Conchomorph (Snail)]] as 32 byte records, though many of the older files show 34 byte records.

    type

    person = RECORD
        WOpening: real;
        DDisplacement: real;
        SShape: real;
        TTranslation: real;
        Coarsegraininess: integer;
        Reach: integer; 
        GeneratingCurve: integer;
        TranslationGradient: real;
        DGradient: real;
        Handedness: -1..1;
    END;

Six reals and three integers is 6 * 4 + 3 * 2 = 24 + 6 = 30. Followed by two bytes of padding, one
byte of handedness, and one byte of padding?

# List of Saved Animals (most recent first)
* Modified whelk (32 bytes, 2 April 1995 18:03)

        3fd9999a0000000040666666408000000002000600803f8000004082c1900182

* Shell Album (420 bytes, 7 March 1994 20:47. Factors of 420 are 2 x 2 x 3 x 5 x 7)
* Antelope horn (34 bytes, 19 January 1994 20:56)

        40a000003ecccccd3f99999a4100000042480000010a0002000200003f8000000114

* Spirula (34 bytes, 17 January 1994 13:52)

        404000003f0000003f8000000000000042480000014b0008000300003f8000000182

* Large album (8 * 34 = 272 bytes, 17 January 1994 12:10)

        447a0000000000003f99999a3f00000042a00000014b0002000100003f8000000182
        3fc000000000000040a0000040c9999a42a00000014b0004000c00823f8000000182
        3fc00000000000004080000040c9999a42a00000014b0002000c008c3f8000000182
        3fcccccd00000000400000003fe6666642a00000014b0003000c00923f8000000182
        3fcccccd00000000404000004060000042a00000014b00040008009a3f6666660182
        40200000000000003f8000003fc0000042a00000014b00020006008c3f6666660182
        3fcccccd00000000400000003fb3333342a00000014b0003000c008e3f0000000182
        461c4000000000003f8000000000000042a0000001530002000300823f8000000182

* Shell album (3 * 34 = 102 bytes, 17 January 1994 12:05)
* White Pacific Atys (34 bytes, 17 January 1994 11:43)
* Bubble (34 bytes, 17 January 1994 11:23)
* Solid Pupa (34 bytes, 17 January 1994 11:17)
* Glory of the Sea (34 bytes, 17 January 1994 11:12)
* Moon (34 bytes, 17 January 1994 10:55)
* Ivory Cone (34 bytes, 17 January 1994 10:47)
* Oyster (34 bytes, 15 January 1994 17:33)
* SQUASHED AMMONITE (34 bytes, 14 January 1994 12:21)
* TEST ALBUM (354 bytes, 14 January 1994 12:11. Factors of 354 are 2,3,6,59,118,177)
* Square Snail (320 bytes, 14 January 1994 12:03)
