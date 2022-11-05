Scales can be written manually by typing them in to the **Scale data** text field. Enter one interval per line. Do not enter 1/1 on the first line as it is already assumed that the first note is 1/1.

![image](https://user-images.githubusercontent.com/1253499/200109648-9155f5ad-4c0d-4dc1-bf64-c3d884627adc.png)

## Interval types
* Values with a period (.) are [cents](https://en.wikipedia.org/wiki/Cent_(music)): e.g. 701.955
* Values with a slash (/) are ratios (of frequencies): e.g. 3/2 (the ratio between 300Hz and 200Hz or 600Hz and 400Hz)
* Values with a comma (,) are decimal numbers (ratios of frequencies): e.g. 1,5 = 3/2
* Values with a backslash (n\m) are n degrees of m-EDO: e.g. 7\12 (a fraction of 7/12 of the octave in pitch-space i.e. 2<sup>7/12</sup> ≈ 1,498)
* N-of-EDO values generalize to N-of-EDJI with the JI ratio defined in angle brackets: e.g. 2\5<3> (a fraction of 2/5 of the tritave in pitch-space i.e. 3<sup>2/5</sup> ≈ 1,552
* Values between a square and an angle bracket are [monzos](https://en.xen.wiki/w/Monzo): e.g. [-4 4 -1> = 2<sup>-4</sup>·3<sup>4</sup>·5<sup>-1</sup> = 81/80
* Values can be freely combined using plus (+) and minus (-): e.g. 3/2 - 1.955

Note that plus (+) and minus (-) operate in pitch/monzo space so 3/1 + 5/1 = 3·5 = 15/1 (not 8/1 as you would get if addition was done in frequency-space).