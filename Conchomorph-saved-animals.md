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