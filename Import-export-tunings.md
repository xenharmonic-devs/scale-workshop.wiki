## Import
Scale Workshop supports import of Scala .scl files and AnaMark .tun files. (Korg 'logue .mnlgtuns/.mnlgtuno', is still being worked on.)
Click the _New scale_ drop down on the _Build scale_ tab and then click _Import .scl_ or _Import .tun_.

## Convert
Convert .scl or convert .tun tunings by importing them and then exporting.

## Export
Many synthesizers support microtonal scales. Usually they will require some format of tuning file. Scale Workshop supports many of the popular formats.

To see a list of synths that support microtonal scales, see the [List of Microtonal Software Plugins](https://en.xen.wiki/w/List_of_Microtonal_Software_Plugins) on the Xenharmonic Wiki.

### AnaMark TUN (.tun)
If your synth supports .tun format, then please refer to its manual to find how to load the .tun file.

### Scala scale (.scl)
If your synth supports .scl format, then please refer to its manual to find how to load the .scl file.

### Scala keyboard mapping (.kbm)
Scale Workshop does not support arbitrary keyboard mappings, however it can output a .kbm file with linear mapping that has your chosen base MIDI note and base frequency. (Arbitrary mapping support is planned for a future release.)

### Max/MSP coll (.txt)
When building synths in Max/MSP try using a _coll_ object rather than an _mtof_ object. _Coll_ can load a specially-formatted text file containing a list of frequencies. Scale Workshop exports this kind of text file for you. Set up your _coll_ object as below, and click the _read_ button to bring up a load file dialog.

![image](https://user-images.githubusercontent.com/1253499/180639150-df1ee5a6-c752-4d22-b1fe-7ff6c0d9700c.png)

Then when you input MIDI note numbers to the _coll_ object, it will output the desired frequency.

### PureData text (.txt)
When building synths in PureData try using a text object rather than an _mtof_ object. The text object can load a specially-formatted text file containing a list of frequencies. Scale Workshop exports this kind of text file for you. Then when you input MIDI note numbers to the text object, it will output the desired frequency.

### Kontakt script (.txt)
Kontakt's scripting environment allows you to retune each key to any pitch. Scale Workshop can export this script for you automatically. Once exported, copy and paste the contents of the script into the script editor of your Kontakt instrument.

### Soniccouture tuning file (.nka)
Tuning format for Soniccouture's sampled instruments for Kontakt.

### Harmor Pitch Map (.fnv)
Harmor allows retuning keys from C0 to C10 for up to 5 octaves up or down from 12 EDO. To do so, go to the _Pitch_ tab, then _Keyboard mapping_. Click the small arrow at the bottom left and select _Open State File..._. From there, open the file that you exported from Scale Workshop. You will have to do this for every part that you use (A and/or B).

### Sytrus Pitch Map (.fnv)
Sytrus allows retuning keys from C0 to C10 for up to 4 octaves up or down from 12 EDO. **Warning: You won't be able to slide notes. If you do, the pitch will be incorrect.** To do so, go to operator you want to retune, select the _Pitch_ tab, then _Keyboard mapping_. Click the small arrow at the bottom left and select _Open State File..._. From there, open the file that you exported from Scale Workshop. Then, turn PE (Pitch Envelope) knob to the maximum value.

### Korg Sound Librarian Scale/Octave (.mnlgtuns/.mnlgtuno)
These are for the Sound Librarian software associated with Korg's Monologue, Minilogue, and Prologue synths, and can be loaded with the _File > Load Single Scale_ menu option. The _Scale_ format follows the MIDI 1.0 _Bulk Tuning Dump_ specification that allows for a 128-note table defined in semitones plus .0061 cents of precision with a supported frequency range of 8.1758 Hz to 12543.875 Hz. The _Octave_ format follows the _Scale/Octave Tuning Dump_ MIDI specification and only allows for 12 defined notes that will automatically repeat at the octave. Scales with more than 12 notes will be cut off, and pitches can only deviate from standard tuning by -64/+63 cents.

### Deflemask 'fine tune' reference (.txt)
Exports a reference sheet to help you make microtonal music using the Deflemask tracker. Notes in Deflemask can have a _fine tune_ property. This reference sheet will show you the data you need to input.

### Reaper Note Name Map (.txt)
Reaper allows all 128 rows in its piano roll MIDI editor to have a custom label. This export option gives each note a label based on its pitch, with some other properties depending on the selected options.
* **Pitch format** _Scala data_ will preserve the notes' notation, keeping ratios when possible and allowing for mixed notations. For _Cents_, _Frequencies_, and _Decimals_, each interval will be converted to the chosen format. _Degrees_ will simply use _N\D_ notation where _N_ is the scale degree and _D_ is the number of notes the scale has.
* **Show period number** will put the octave/period number of the interval after the pitch label.
* **Accumulate period in pitch** will transpose each interval by the number of periods it is from the base note. It will try to preserve the notation of the interval, but will fallback to cents if it's not possible.
* **Base period number** will shift the base note from unison by this many periods. For example if you want your the base note & frequency to be note 48 at 256 Hz, but want unison to be an octave higher with note 60 at 512 Hz, you can set this to -1 period, meaning the base note & frequency is shifted one period below unison.
* **Base cents value** and **Base degree** allow you to set a different value for the base note in cents or degrees respectively, similar to the _Base Period Number_ option. In most cases this should be 0.

Reaper will look for these files by default in:

* **Windows** - C:\Users\[username]\AppData\Roaming\REAPER\MIDINoteNames
* **macOS** - /Users/[username]/Library/Application Support/REAPER/MIDINoteNames

A shortcut to the REAPER folder is in Reaper's _Option_ menu, _Show REAPER resource folder in explorer/finder_.
To use a note name map, select the _Named notes_ view in the MIDI editor (the option next to the piano icon in the toolbar) and load the file with _File > Note/CC names > Load Note/CC names from file_.
_Note: These are only labels - you must retune the synth to hear the displayed notes in the piano roll._

![image](https://user-images.githubusercontent.com/1253499/180639566-0543df4d-414a-4b04-b33b-27f010d516fa.png)

