# Monochrome biomorph

Monochrome biomorphs are the first of the four original biomorph species created for Blind Watchmaker. 

# Genome

The monochrome biomorph genome has 16 genes. 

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

Four application-defined types are referenced in the genome. 'chromosome' is an array 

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