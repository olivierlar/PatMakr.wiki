* `sequenceLength = 10` with the only pattern level available, one pattern many time: 
`nbLevels = 1`, `from = .Lowest` (or `.Highest`, which is the same), `levelType = .OnePatternManyTypes`
   * `patternLength = sequenceLength * 3/10 = 3`, `nbPatterns = 1`, `nbOccs = sequenceLength*2/3/patternLength = 2`
   * Initially `S = 0 0 0 0 0 0 0 0 0 0`
   * We randomly find a substring of length 3 and replace each 0 with a new symbol, for instance: `S = 0 0 0 0 0 0 1 2 3 0`
   * For the second occurrence (the destination), we find another substring of length 3 and replace its content with the content from the source (`1 2 3`), for instance: `S = 0 0 1 2 3 0 1 2 3 0`