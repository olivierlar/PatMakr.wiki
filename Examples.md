* `sequenceLength = 10` with the only pattern level available, one pattern repeated many time: 
`nbLevels = 1`, `from = .Lowest` (or `.Highest`, which is the same), `levelType = .OnePatternManyTypes`
   * `patternLength = sequenceLength * 3/10 = 3`, `nbPatterns = 1`, `nbOccs = sequenceLength*2/3/patternLength = 2`
   * Initially `S = 0 0 0 0 0 0 0 0 0 0`
   * We randomly find a substring of length 3 and replace each 0 with a new symbol, for instance: `S = 0 0 0 0 0 0 1 2 3 0`
   * For the second occurrence (the destination), we find another substring of length 3 and replace its content with the content from the source (`1 2 3`), for instance: `S = 0 0 1 2 3 0 1 2 3 0`

* Same but this time many patterns repeated once: 
`levelType = .ManyPatternsTwice`
   * `patternLength = 3`, `nbOccs = 2`, `nbPatterns =  sequenceLength/patternLength/3 = 1`, hence this corresponds to the same specifications. This is a general rule: on the highest level, the `levelType` does not change anything.

* `sequenceLength = 100` with the highest pattern level only: 
`nbLevels = 1`, `from = .Highest`, `levelType = .OnePatternManyTypes` (or `.ManyPatternsTwice`, which corresponds to the same thing, as explained in the previous example)
   * `patternLength = 30`, `nbPatterns = 1`, `nbOccs = 2`
   * Initially `S = 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0`
   * We randomly find a substring of length 30 and replace each 0 with a new symbol, for instance: `S = 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0`
   * For the second occurrence (the destination), we find another substring of length 30 and replace its content with the content from the source (`1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30`), for instance: `S = 0 0 0 0 0 0 0 0 0 0 0 0 0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0`. Note here that there has been an overlap of the destination to a prefix of the source, so the actual pattern is not of length 30 but of length 22.

* `sequenceLength = 100` with the lowest pattern level only, one pattern repeated many time:
`nbLevels = 1`, `from = .Lowest`, `levelType = .OnePatternManyTypes`
   * `patternLength = 3`, `nbPatterns = 1`, `nbOccs = 22`
   * Initially `S = 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0`
   * We randomly find a substring of length 3 and replace each 0 with a new symbol, for instance: `S = 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 1 2 3 0`
   * For the second occurrence (first destination), we find another substring of length 3 and replace its content with the content from the source (`1 2 3`), for instance: `S = 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 1 2 3 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 1 2 3 0`
   * Same for the third occurrence (second destination): `S = 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 1 2 3 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 1 2 3 0 0 0 0 0 0 0 0 1 2 3 0`
   * And so on. When all occurrences have been defined, we might obtain for instance: `S = 0 0 0 0 1 1 1 2 3 0 0 1 2 3 0 0 0 0 1 2 3 0 0 0 0 1 2 3 0 0 0 0 1 2 3 0 0 0 0 0 0 0 0 0 0 0 0 0 0 1 2 3 0 0 0 0 1 1 2 3 3 1 2 3 0 0 1 2 3 1 2 3 0 1 2 3 0 0 0 0 0 1 2 3 1 1 2 3 0 1 1 2 3 0 0 0 1 2 3 0`