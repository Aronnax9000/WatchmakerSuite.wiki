The [[monochrome biomorph|Monochrome biomorph]] [[genome|Genome]] has 16 [[genes|Gene]]. 

## Original Pascal Source
In 'Monochrome WatchMaker/Globals', the monochrome biomorph genome is defined as a Pascal RECORD type called 'person'. Among 'person's field declarations are four fields of the custom data types chromosome, SwellType, CompletenessType, and SpokesType. The custom types definitions, and the definition of the 'person' genome record, are as below:

    TYPE

        chromosome = ARRAY[1..9] OF Integer;
	
        SwellType = (Swell, Same, Shrink);

        CompletenessType = (Single, Double);

        SpokesType = (NorthOnly, NSouth, Radial);

        person = RECORD
			gene: chromosome;
			dgene: ARRAY[1..10] OF SwellType;
			SegNoGene: Integer;
			SegDistGene: Integer;
			CompletenessGene: CompletenessType;
			SpokesGene: SpokesType;
			tricklegene, mutsizegene, mutprobgene: Integer;
		END;

Four application-defined types are referenced in the genome. 'chromosome' is an array of nine integers.
The field 'dgene' is an array of 10 [[SwellType]] values: the allowed values for each SwellType are Shrink, Same, and Swell. 

Each SwellType value applies to one integer gene: from Gene 1 through 9, with the 10th SwellType value applying to [[SegDistGene]].

## Pascal Second Edition

In Monochrome/unit_globals.pas:

		person = record
				gene: chromosome;
				dgene: array[1..10] of SwellType;
				SegNoGene: Integer;
				SegDistGene: Integer;
				CompletenessGene: CompletenessType;
				SpokesGene: SpokesType;
				tricklegene, mutsizegene, mutprobgene: Integer;
			end;  

## WatchmakerSuite (Java)

In the Java reference implementation of Blind Watchmaker, the class [MonochromeGenome](https://aronnax9000.github.io/WatchmakerSuite/javadoc/WatchmakerDawkinsMono/net/richarddawkins/watchmaker/morphs/mono/genome/MonochromeGenome.html) defines the
monochrome biomorph genome. Its toGeneArray() method returns the genes in order:

        Gene[] theGenes = new Gene[16];

        theGenes[0] = gene1;
        theGenes[1] = gene2;
        theGenes[2] = gene3;
        theGenes[3] = gene4;
        theGenes[4] = gene5;
        theGenes[5] = gene6;
        theGenes[6] = gene7;
        theGenes[7] = gene8;
        theGenes[8] = gene9;
        theGenes[9] = segNoGene;
        theGenes[10] = segDistGene;
        theGenes[11] = completenessGene;
        theGenes[12] = spokesGene;
        theGenes[13] = trickleGene;
        theGenes[14] = mutSizeGene;
        theGenes[15] = mutProbGene;
