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

* `sequenceLength = 100` with both pattern levels available, one pattern repeated many time:
`nbLevels = 2`, `levelType = .OnePatternManyTypes`
   * We start from the lowest level: `patternLength = 3`, `nbPatterns = 1`, `nbOccs = 22`
      * We obtain a sequence following exactly the same specifications than our previous example, for instance this time: `S = 0 0 0 0 0 0 0 0 0 0 1 2 3 0 0 1 2 3 0 0 0 1 2 3 1 2 3 0 0 0 0 1 2 1 2 3 0 0 0 0 0 0 1 2 3 1 2 3 1 2 3 3 0 1 2 3 0 0 0 1 2 3 0 0 0 0 0 0 0 0 0 0 0 0 1 2 3 0 0 1 2 3 0 0 0 0 0 0 1 2 3 2 3 0 1 2 3 2 3 0`
   * We then jump to the higher level:  `patternLength = 30`, `nbPatterns = 1`, `nbOccs = 2`
      * We randomly find a substring of length 30 and replace each 0 with a new symbol, for instance: `S = 0 0 0 0 0 0 0 0 0 0 1 2 3 0 0 1 2 3 0 0 0 1 2 3 1 2 3 0 0 0 0 1 2 1 2 3 0 0 0 0 0 0 1 2 3 1 2 3 1 2 3 3 0 1 2 3 0 0 0 1 2 3 0 0 4 5 6 7 8 9 10 11 12 13 1 2 3 14 15 1 2 3 16 17 18 19 20 21 1 2 3 2 3 22 1 2 3 2 3 0`
      * For the second occurrence (the destination), we find another substring of length 30 and replace its content with the content from the source (`4 5 6 7 8 9 10 11 12 13 1 2 3 14 15 1 2 3 16 17 18 19 20 21 1 2 3 2 3 22`), for instance: `S = 0 0 0 0 0 0 0 0 0 0 1 2 3 0 0 1 2 3 0 0 0 1 2 3 1 2 3 0 0 0 0 1 2 1 2 3 0 0 0 0 0 0 1 2 3 1 2 3 4 5 6 7 8 9 10 11 12 13 1 2 3 14 16 1 2 3 16 17 18 19 20 21 1 2 3 2 3 22 15 1 2 3 16 17 18 19 20 21 1 2 3 2 3 22 1 2 3 2 3 0`.

* `sequenceLength = 100` with the lowest pattern level only, many patterns repeated once:
`nbLevels = 1`, `from = .Lowest`, `levelType = .ManyPatternsTwice`
   * `patternLength = 3`, `nbPatterns = 11`, `nbOccs = 2`
   * Initially `S = 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0`
   * We randomly find a substring of length 3 and replace each 0 with a new symbol, for instance: `S = 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 1 2 3 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0`
   * For the second occurrence (destination), we find another substring of length 3 and replace its content with the content from the source (`1 2 3`), for instance: `S = 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 1 2 3 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0`. Here, by chance, the source and destination are exactly at the same place, so nothing is changed.
   * Same for the second pattern, we randomly find a substring of length 3 and replace each 0 with a new symbol, for instance: `S = 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 4 5 6 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 1 2 3 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0`
   * This new pattern `4 5 6` is repeated somewhere else: `S = 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 4 5 6 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 4 5 6 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 1 2 3 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0`
   * We do the same for the 9 remaining patterns and we obtain something like for instance: `S = 0 0 0 0 0 0 12 13 14 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 10 11 4 5 6 0 7 8 9 0 0 0 0 3 20 21 0 0 0 17 18 19 4 5 6 0 0 0 0 20 21 22 12 13 14 0 0 0 9 10 11 0 0 7 8 9 0 7 8 17 18 19 4 2 3 20 21 22 0 0 0 15 16 12 0 0 0 0 0 0 0 0`

* `sequenceLength = 100` with both pattern levels available, many patterns repeated once:
`nbLevels = 2`, `levelType = .ManyPatternsTwice`
   * We start from the lowest level: `patternLength = 3`, `nbPatterns = 11`, `nbOccs = 2`
      * We obtain a sequence following exactly the same specifications than our previous example, for instance this time: `S = 0 0 0 0 0 4 5 6 0 0 0 0 22 23 24 0 0 0 0 0 13 14 15 0 0 0 0 0 0 0 0 23 24 25 0 7 2 3 16 0 0 0 0 0 0 0 0 0 0 0 0 0 0 1 22 23 24 25 0 0 19 20 21 3 0 0 0 19 20 21 0 0 0 0 0 0 0 4 5 6 10 11 12 9 10 11 12 17 18 8 9 10 0 0 0 12 17 18 0 0`
   * We then jump to the higher level:  `patternLength = 30`, `nbPatterns = 1`, `nbOccs = 2`
      * We randomly find a substring of length 30 and replace each 0 with a new symbol, for instance: `S = 0 0 0 0 0 4 5 6 0 0 0 0 22 23 24 0 0 0 0 0 13 14 15 0 0 0 0 0 0 26 27 23 24 25 28 7 2 3 16 29 30 31 32 33 34 35 36 37 38 39 40 41 42 1 22 23 24 25 43 0 19 20 21 3 0 0 0 19 20 21 0 0 0 0 0 0 0 4 5 6 10 11 12 9 10 11 12 17 18 8 9 10 0 0 0 12 17 18 0 0`
      * For the second occurrence (the destination), we find another substring of length 30 and replace its content with the content from the source (`26 27 23 24 25 28 7 2 3 16 29 30 31 32 33 34 35 36 37 38 39 40 41 42 1 22 23 24 25 43`), for instance: `S = S = 0 0 0 0 0 4 5 6 0 0 0 0 22 23 24 0 0 0 0 0 13 14 15 0 0 0 0 0 0 26 27 23 24 25 28 7 2 3 16 29 30 31 32 33 34 35 36 37 38 39 40 41 42 1 22 23 24 25 43 0 19 20 21 3 26 27 23 24 25 28 7 2 3 16 29 30 31 32 33 34 35 36 37 38 39 40 41 42 1 22 23 24 25 43 0 12 17 18 0 0`.