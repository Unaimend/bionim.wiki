The De Bruijn graph is a basic data structure used in assembly of genomes

##

```nim
import biobim

let s1: string = "ACTGTC"
let kmerLength: int = 3

var g: DeBruijnGraph = build(s1, kmerLength)
d.toDot("example") #This creates a file named example.dot
```
The you have to execute 
`dot -Tpng example.dot -o exaple.png`
This of course requires that the `dot` package is install on your system.
This should render a graph which looks like this.

[[https://github.com/Unaimend/bionim/blob/working/img/example.png|alt=octocat]]


