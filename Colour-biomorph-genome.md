The colour biomorph genome builds on the [[monochrome biomorph genome]] by introducing extra genes for color, limb shape (Rectangle, Stick, or Oval), and limb fill type (open, filled).

# Original Pascal Source

        type
                SwellType = (Swell, Same, Shrink);
                HorizPos = (LeftThird, MidThird, RightThird);
                VertPos = (TopRung, MidRung, BottomRung);
                SmallNumber = -1..1;
                chromosome = array[1..9] of INTEGER;
                Compass = (NorthSouth, EastWest);
                CompletenessType = (Single, Double);
                SpokesType = (NorthOnly, NSouth, Radial);
                LimbType = (Stick, Oval, Rectangle);
                LimbFillType = (Open, Filled);
		person = record
                        gene: chromosome;
                        colorgene: array[1..8] of Longint;{index in clut}
                        BackColorGene: LongInt;{index in clut}
                        dgene: array[1..10] of SwellType;
                        SegNoGene: INTEGER;
                        SegDistGene: INTEGER;
                        CompletenessGene: CompletenessType;
                        SpokesGene: SpokesType;
                        tricklegene, mutsizegene, mutprobgene: INTEGER;
                        LimbShapeGene: LimbType;
                        LimbFillGene: LimbFillType;
                        ThicknessGene: INTEGER;
                        bioPicture: picHandle;
                end;