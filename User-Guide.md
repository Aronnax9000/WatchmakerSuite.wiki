# Introduction to Blind Watchmaker

<em>Portions of this text are adapted from the books and television programs ''The Blind Watchmaker'', ''Climbing Mount Improbable'', and ''Growing Up in the Universe'', Copyright Richard Dawkins and used by permission.</em>

Evolution, the process by which new species arise from common ancestors, ordinarily happens very slowly, so that we may not be able to see the effects of evolution in a single human lifetime. But we can imitate evolution on the computer, speeding up the process so that we can see evolution happening very quickly. The Blind Watchmaker suite of programs by Richard Dawkins does this using creatures called "biomorphs." (There was originally only one species of biomorph, now called '[[monochrome biomorphs|Monochrome biomorph]]', and it is this monochrome species which we will use for the following examples.)

![3x3 Monochrome Biomorphs Breeding Grid](https://aronnax9000.github.io/WatchmakerSuite/img/MonoBreed3x3.png)

These are 'biomorphs'. The biomorph in the center square is the parent biomorph, and around her are eight biomorph offspring. The offspring resemble the parent closely, but there may be differences -- 'mutations'. 

The images of the biomorphs are not stored in the computer before the program runs. Instead, the biomorphs are 'grown' from a set of numbers inside the computer called 'genes', by analogy with the genes we carry within living cells. The collection of genes that determines the makeup of a particular biomorph is called its 'genome,' and the process by which the program constructs the body ('phenotype') of the biomorph is the biomorph's 'embryology'.

Here are the genes for the parent biomorph in the above diagram.


![3x3 Monochrome Biomorphs Breeding Grid](https://aronnax9000.github.io/WatchmakerSuite/img/MonoGenomeGeneration1.png)

The Watchmaker program allows us to 'breed' biomorphs, by selecting one of the offspring as the parent of a new 'litter' of biomorphs (we are also permitted to breed a new litter from the same parent biomorph as before.) The biomorph in the upper left square looks the most strikingly different from its parent. If we select that biomorph, it moves to the center, and becomes the parent of a new litter:

![3x3 Monochrome Biomorphs Breeding Grid](https://aronnax9000.github.io/WatchmakerSuite/img/MonoBreed3x3Generation2.png)

Each offspring resembles its parent because it is 'grown' from a set of 'genes' copied faithfully from the parent's genes. After they are copied, the program randomly selects one or more of the genes and applies a 'mutation', a random change to the gene's numeric value. Here is the genome for the parent biomorph in the first generation again, followed by the genome for the offspring we selected to be the parent of the next generation. 

![Monochrome biomorph parent genome](https://aronnax9000.github.io/WatchmakerSuite/img/MonoGenomeGeneration1.png)

![Monochrome biomorph offspring genome](https://aronnax9000.github.io/WatchmakerSuite/img/MonoGenomeGeneration2.png)

If we compare the two genomes closely, we can see several differences, mutations introduced by the program. For example, the second gene has changed from a value of -20 in the parent to a value of -25 in its offspring. Other mutations have taken place in genes 4, 5, 6 and 7.

# Different Species of Biomorph

The biomorphs presented above are more specifically called 'monochrome biomorphs', the first of the four original kinds, or 'species' of biomorph developed by Richard Dawkins. The others are 'colour biomorphs', 'arthromorphs', and 'snails' (also called 'conchomorphs'.) Each of these species comes with its own kind of genome. Colour biomorphs have the same genes as Monochrome biomorphs, plus additional genes for color and the primitive geometric shapes which comprise colour biomorph bodies. Here is a litter of colour biomorphs, together with their parent.

![Colour Biomorphs Breeding Grid](https://aronnax9000.github.io/WatchmakerSuite/img/Colour3x3.png)

Arthromorphs are named because of their resemblance to real arthropods, such as insects. Arthromorph genomes contain a variable number of genes, which can increase by 'duplication' mutations, and decrease by 'deletion' mutations. Such mutations occur in real living things. A duplicated gene may result in an animal's body having a greater number of segments in segmented structures, such as legs, or the overall plan of the body itself. Here is a litter of arthromorphs.

![Arthromorphs Breeding Grid](https://aronnax9000.github.io/WatchmakerSuite/img/Arthromorphs5x3.png)

Finally, Dawkins created 'snail biomorphs', or 'conchomorphs'. These biomorphs resemble the shells of molluscs such as snails and bivalves. Here is a litter of conchomorphs.

![Conchomorphs Breeding Grid](https://aronnax9000.github.io/WatchmakerSuite/img/ConchoMorphs.png)

# Program Modes

The above illustrations show the Watchmaker program in 'breeding' mode. The program has several other modes which allow us to explore different aspects of biomorph biology and evolution. 

[['Engineering' mode|Engineering mode]] allows us to make changes to a biomorph's genes, and to see, in real time, the effects that our changes to the genome have on the body of the biomorph grown from the new gene values. 

'Pedigree' mode allows us to construct a 'family tree' of biomorphs, starting with a single parent. Multiple generations of offspring are shown in the same view, with lines indicating the relationship between parent and offspring.

'Triangle' mode takes any three biomorphs we choose, and presents them as the vertices of a triangle. We can create offspring that are hybrids of the genome of the three biomorphs, with the genes of the offspring calculated as an average of the genes of the three biomorphs at the vertices of the triangle, based on their relative distances to the offspring. This mode lets us visualise a conceptual space of biomorphs, where physical distance is related to the degree of genetic difference between biomorphs.

Each of the biomorphs in the program keeps track of its parent and its offspring. We can choose to record a lineage of biomorphs, called a 'fossil record' which we then populate via the breeding and/or pedigree modes. At any time, we can view the fossil record, exploring the ancestry of the newest biomorph back through the generations to its original parent biomorph.