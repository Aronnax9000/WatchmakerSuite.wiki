# Handedness (conchomorph)

Handedness is a gene possessed by [[conchomorphs|Conchomorph (Snail)]] in Blind Watchmaker. The gene can have one of two values: 'left', and 'right'.

# Dawkins' original Pascal Source

Handedness is defined as an integer range from -1..1 in the file Snails/Global, line 242, as part of the definition of the conchomorph (snail) genome, a Pascal RECORD definition called 'person':

 
	person = RECORD
			WOpening, DDisplacement, SShape, TTranslation: real;
			Coarsegraininess, Reach, GeneratingCurve: integer;
			TranslationGradient, DGradient: real;
			Handedness: -1..1;
		END;