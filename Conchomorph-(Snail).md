# Conchomorph (snail)
Conchomorphs, or snails, are one of the four original biomorph types in the original version of Blind Watchmaker. The bodies of conchomorphs resemble those of molluscs, such as whelk, abalone, and snails. Remarkably for their lifelike appearance, the conchomorph genome is the smallest of all of the biomorph genomes, consisting of only a few genes which determine the overall geometry of the conchomorph's body (its 'shell', in the specialised language of conchomorphology), with an optional extra gene which specifies the shape of the shell's cross section (the cross section is an oval otherwise.)

# Genome
## Original Pascal Source

The conchomorph genome is specified in the file Snails/Globals, line 238:

	person = RECORD
			WOpening, DDisplacement, SShape, TTranslation: real;
			Coarsegraininess, Reach, GeneratingCurve: integer;
			TranslationGradient, DGradient: real;
			Handedness: -1..1;
		END;

## Pascal Second Edition

In Snails/unit_snail_types.pas:

	person = record
			WOpening, DDisplacement, SShape, TTranslation: real;
			Coarsegraininess, Reach, GeneratingCurve: integer;
			TranslationGradient, DGradient: real;
			Handedness: -1..1;
		end;

## WatchmakerSuite (Java)

The conchomorph genome is specified as the class [SnailGenome], the javadoc for which can be found here: (https://aronnax9000.github.io/WatchmakerSuite/javadoc/WatchmakerDawkinsSnails/net/richarddawkins/watchmaker/morphs/concho/genome/SnailGenome.html)