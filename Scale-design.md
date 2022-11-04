Scale Workshop allows you to create musical scales either by manual data input or by selecting menu options. We'll cover the menu options first.

Start by clicking the _New scale_ drop down on the left column of the _Build Scale_ tab. Select from equal temperament, rank-2 temperament, etc.

## Equal temperaments
[Equal temperaments](https://en.xen.wiki/w/Equal-step_tuning) are scales where every step is of equal size. The most well-known example perhaps is 12-tone equal temperament (12edo) which divides an octave into 12 equal parts and is the standard tuning in the West. Other well known equal tempered scales include 24edo (quartertones), 19edo and 31edo.

To create a new equal temperament scale click _New Scale > Equal temperament_ and then enter values to create the scale.

* **Number of divisions** refers to the number of equal divisions of the octave (or some other interval), when entering data through this field it also corresponds to the number of notes in your scale.

* **Relative steps** allows you to specify a mode in terms of accumulated jumps, for example the major scale in 12edo would be spelled 2 2 1 2 2 2 1. Each entry correspond to a note in your scale.

* **Absolute degrees** allows you to specify a mode in terms of absolute edo degrees, for example a minor scale in 19edo would be spelled 3 5 8 11 13 16 19. Each entry correspond to a note in your scale.

* **Interval to divide** will usually be 2/1 (octave) but could be a different value, for example to make Bohlen-Pierce you would have 13 divisions of 3/1.

## Rank-2 temperament
A rank-2 temperament is constructed from an interval called the generator. It's stacked both up and down starting from 1/1. The result is then reduced by the period. For example taking the generator to be 3/2 and going up twice and down once results in pitches 1/1, 3/2, 9/4 and 2/3. Taking the period to be 2/1 the reduced result is 2/1, 3/2, 9/8 and 4/3. Finally this is sorted by pitch to give 9/8, 4/3, 3/2 and 2/1.

A moment of symmetry (MOS) is a convenient scale size that result in only two step sizes. Those are shown at the bottom and hovering over the button shows you the number of large steps and small steps in the scale.
Using 3/2 as our example generator we get MOS sizes of 2, 3, 5, 7, etc. Hovering over 7 shows *5L 2s* which indicates that the scale has five large steps and two small ones. This scale is known as [diatonic](https://en.xen.wiki/w/5L_2s).

[Rank-2 temperaments](https://en.xen.wiki/w/Tour_of_regular_temperaments#Rank-2_temperaments) can also be created by combining two [vals](https://en.xen.wiki/w/Val) which you can think of as equal divisions of the octave. The resulting temperament will share characteristics from both edos, but is more accurate than either of them when compared with just intonation. When using **Vals** you must always give the **Subgroup / Prime limit**. A subgroup like "2.3.7" means that only fractions involving 2, 3 and 7 are considered when optimizing the tuning. Composite and fractional subgroups like 2.9.5 and 2.3.13/5.19/5 are supported. Vals can be given in [Wart notation](https://en.xen.wiki/w/Val#Shorthand_notation) where the letters of the alphabet starting from *a* correspond primes and letters starting from *q* correspond to everything else.

You're more likely to find comma lists on the Xenharmonic Wiki so those are supported as well. Just copy & paste the list to the text input labeled **Comma list** and a subgroup is automatically inferred. If your list doesn't involve all primes of interest you may have to enter the largest prime in the **Subgroup / Prime limit** field. If everything goes successfully you will see a list of MOS sizes. Clicking on one will calculate the generator and period and take you back to the **Generator** method.

Some temperaments give Multi-MOS scales which have a fraction of the octave as the period. When coming from **Vals** or **Comma list** the number of periods is automatically set to give a scale that repeats at 1200 cents. The **Generators up/down from 1/1** are distributed among the periods.

When using a bright generator *up* corresponds to the number of large (major) intervals and *down* to the number of small (minor) intervals in root position.

### Advanced options
By expanding the **Advanced options** section you can select the tuning method.
* **TE**: Tenney-Euclid least-squares tuning
* **POTE**: Pure octaves Tenney-Euclid, naïve stretching of the TE tuning
* **CTE**: Constrained Tenney-Euclid tuning, more accurate than POTE and the default

**Weights** determine how important each (formal) prime in the subgroup is. The default is an inverse logarithmic weighting.
**Constraints** determine unchanged intervals for CTE. For example 81/80 as the comma list and 2/1, 5/4 as the constraints results in quarter-comma meantone.

## Harmonic series segment
Generate a segment of the harmonic series by specifying the lowest and highest harmonics to be part of the scale. If the highest harmonic is double that of the lowest harmonic then the scale will repeat at the octave.

## Subharmonic series segments
Generate a segment of the subharmonic series by specifying the lowest and highest subharmonics to be part of the scale. If the highest subharmonic is double that of the lowest subharmonic then the scale will repeat at the octave.

## Enumerate chord
Create a scale from a list of harmonics separated by colons.
E.g. 4:5:6:7:8

You can use any intervals besides bare harmonics and use space as a separator instead of the colon. This allows you to copy & paste one-liners such as:
1/1 9/8 39/32 4/3 3/2 13/8 16/9 2/1

## Combination product set
Create a scale by multiplying harmonics in different combinations, reduced by the equave and sorted in ascending order.

[Combination product set (Xenharmonic Wiki)](https://en.xen.wiki/w/Combination_product_set)

## Moment of symmetry scale
MOS scales are generalizations of the diatonic scale where every interval spanning the same number of scale steps comes in at most two different sizes (think of major/minor seconds, major/minor thirds, etc.). They have nice melodic properties and offer a good starting point for designing scales.

In particular this applies to the intervals spanning a single scale step (called the small and large steps) and the MOS scale is defined by the number of small/large steps and their relative sizes. The steps are distributed as evenly as possible and scaled to fit inside an octave (or any other specified equave).

You can also specify the mode (rotation) of the scale using the *Bright generators up* parameter. Brighter modes, such as Lydian in diatonic, have higher *up* values. The value of *up* also specifies the number of large (major) intervals compared to small (minor) ones in root position.

To quickly select a MOS pattern (the number of small and large steps) use the pyramid option.

To explore what MOS patterns are supported by a given equal division of the octave use the EDO option.

[MOS scale (Xenharmonic Wiki)](https://en.xen.wiki/w/MOS_scale)

## Euler-Fokker genus
Euler-Fokker genera are scales that consist of all [divisors](https://en.wikipedia.org/wiki/Divisor) of a given positive integer n, reduced to an octave.
[Euler-Fokker genus (Xenharmonic Wiki)](https://en.xen.wiki/w/Euler-Fokker_genus)

## Dwarf scale
Dwarf scales are just intonation detemperings of equal temperaments. If you apply the *Temper* modifier with the same val as used for the generation of the dwarf you get an equally tempered scale.
[Dwarf (Xenharmonic Wiki)](https://en.xen.wiki/w/Dwarf)

## Cross polytope
Given a list of intervals *Cross polytope* adds their inverses and reduces everything by the octave/equave. The resulting scale is symmetric in pitch and forms a [Cross polytope](https://en.wikipedia.org/wiki/Cross-polytope) in monzo space.

## Span lattice
Stack a number of copies of given intervals on top of one another in all combinations and reduce by the octave/equave. The resulting scale will allow you to repeat the same harmony along each of the "dimensions" given by the original intervals.

## Clear scale
Clears the scale. An empty scale is interpreted the same as a single line of 1/1.

## Additional resources
* [[Scale modification|Scale-modification]]
* [[Importing scales|Import-export-tunings]]
* [[Presets|Presets]]