## Drawing (Monochrome Biomorphs)

The entry point for drawing Monochrome Biomorphs is called "[[Delayvelop|PROCEDURE Delayvelop (Monochrome)]]". The procedure is called with a reference to the biomorph to be drawn (its genome data and the Pic which it owns), and the point at which the biomorph is to be drawn, called "Here".

Delayvelop starts by calling [[Develop|PROCEDURE Develop (Monochrome)]] with the same parameters (the biomorphs' Person struct and the point where drawing is to take place) with a value of true.