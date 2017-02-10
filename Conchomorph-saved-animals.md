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
* Shell Album (420 bytes, 7 March 1994 20:47. Factors of 420 are 2 x 2 x 3 x 5 x 7)
* Antelope horn (34 bytes, 19 January 1994 20:56)
    40a000003ecccccd3f99999a4100000042480000010a0002000200003f8000000114
* Spirula (34 bytes, 17 January 1994 13:52)
* Large album (8 * 34 = 272 bytes, 17 January 1994 12:10)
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
