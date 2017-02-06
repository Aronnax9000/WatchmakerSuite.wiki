# Handedness (conchomorph)

Handedness is a gene possessed by [[conchomorphs|Conchomorph (Snail)]] in Blind Watchmaker. The gene can have one of two values: 'left', and 'right'.

# Original Pascal Source

Handedness is defined as an integer range from -1..1 in the file Snails/Global, line 242, as part of the definition of the conchomorph (snail) genome, a Pascal RECORD definition called 'person':
 
	person = RECORD
			WOpening, DDisplacement, SShape, TTranslation: real;
			Coarsegraininess, Reach, GeneratingCurve: integer;
			TranslationGradient, DGradient: real;
			Handedness: -1..1;
		END;

# Pascal Second Edition

The definition is identical to that of the original Pascal source, and occurs in Snails/unit_snail_types.pas:

	person = record
			WOpening, DDisplacement, SShape, TTranslation: real;
			Coarsegraininess, Reach, GeneratingCurve: integer;
			TranslationGradient, DGradient: real;
			Handedness: -1..1;
		end;

# WatchmakerSuite (Java)

The Java reference implementation of Blind Watchmaker, WatchmakerSuite, specifies a Java enumerated type, called HandednessType. Its definition is this:

    package net.richarddawkins.watchmaker.morphs.concho.genome.type;
    /**
     * Corresponds to handedness in original Snails. -1 is Left, 1 is Right 
     * by (Alan Canon's) translator's convention.
     * @author Alan Canon
     *
     */
    public enum HandednessType {
    	Left, Right
    }