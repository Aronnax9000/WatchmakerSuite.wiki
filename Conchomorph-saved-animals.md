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
* Shell Album (420 bytes, 7 March 1994 20:47)
* Antelope horn ()
* Spirula
* Large album
* Shell album 
* White Pacific Atys
* Bubble
* Solid Pupa
* Glory of the Sea
* Moon
* Ivory Cone
* Oyster (34 bytes, 15 January 1994 17:33)
* SQUASHED AMMONITE (34 bytes, 14 January 1994 12:21)
* TEST ALBUM (354 bytes, 14 January 1994 12:11)
* Square Snail (320 bytes, 14 January 1994 12:03)
