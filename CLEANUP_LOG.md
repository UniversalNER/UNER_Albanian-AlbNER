# Data cleanup log

Changes made to the released AlbNER files (`train.txt`, `dev.txt`, `test.txt` from
<http://hdl.handle.net/11234/1-5214>) before relabelling. Line numbers refer to those
original files, which were not modified. The text of the sentences was not changed.

- train.txt:8579  '(1' -> '(' + '1'  (split attached parenthesis)
- train.txt:7568  'shembull,' -> 'shembull' + ','  (split attached comma)
- train.txt: removed duplicate sentence (later/2nd occurrence, original lines 6098-6119, identical tokens+tags to the first occurrence at line 5048 verified pre-deletion): 'Arabia Saudite është Monarki...'
- train.txt:4888  'Shegelit,' -> 'Shegelit' (B-PER) + ','  (split attached comma)
- train.txt:4528  'p.e.s.'  left unchanged -- genuine abbreviation (para erës sonë, BCE), not a typo; splitting would destroy it
- train.txt: removed duplicate sentence (later/2nd occurrence, original lines 2542-2559, identical tokens+tags to the first occurrence at line 18 verified pre-deletion): 'Nga të dhënat e historisë...'
- train.txt:1022  'pëllëmbë,' -> 'pëllëmbë' + ','  (split attached comma)
- train.txt:863  serbisht  I-MISC (dangling) -> B-MISC (own nationality-word span, unrelated to 'Turqisht')
- train.txt sentence ending '...Anglisht dhe Hindi': left unchanged -- genuinely ends here in source, not fabricating a period
- train.txt sentence ending '...Kuvendin e Pejës': left unchanged -- genuinely ends here in source, not fabricating a period
- train.txt sentence ending '...karrierës letrare ,': left unchanged -- genuinely ends here in source, not fabricating a period
- train.txt sentence ending '...viti 4000 p.e.s.' (see p.e.s. note above): left unchanged -- genuinely ends here in source, not fabricating a period
- train.txt sentence ending '...forcave osmane': left unchanged -- genuinely ends here in source, not fabricating a period
- train.txt: stripped stray trailing spaces/tabs on 779 lines
- test.txt:4507  'i'  O + I-MISC (two labels on one line) -> I-MISC (parallels 'vjeshta e tretë' elsewhere in the same sentence)
- test.txt:5092  Perandorisë  I-MISC (dangling) -> B-MISC (own historical-polity span, 'Perandorisë Bizantine', distinct from the preceding 'perëndim të' LOC span)
- test.txt sentence ending '...Gjirokastrës ,': left unchanged -- genuinely ends here in source, not fabricating a period
- test.txt sentence ending "...Historia e Skënderbeut ''": left unchanged -- genuinely ends here in source, not fabricating a period
- test.txt: stripped stray trailing spaces/tabs on 423 lines
- dev.txt: stripped stray trailing spaces/tabs on 134 lines
- dev.txt: no content changes -- checked against all five defect classes, genuinely clean
