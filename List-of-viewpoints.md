Based on [Pearce (2005)](http://webprojects.eecs.qmul.ac.uk/marcusp/papers/Pearce2005.pdf) especially Table 5.2, p 80 and the relevant source code - mostly in the subdirectory <code>viewpoints</code>. Entry order is based on category, then order of appearance in source file.

# Basic Viewpoints 

Unless otherwise indicated, these give information about the last event in the sequence

* *onset:* Start time in basic time units (by default a crotchet, or quarter note, is 24 units)
* *cpitch:* Midi pitch number, where chromatic notes are counted up and down from middle C = 60
* *dur:* Duration in basic time units
* *keysig:* Integer indicating the position of the key signature on a line of fifths with C major = 0. Corresponds to a positive count of the number of sharps or a negative count of the number of flats (as long as the range is limited to +/-7, avoiding double accidentals).
* *mode:* Major = 0, minor = 9 (reflecting the fact that the minor mode corresponds to rotation of the pitch class set corresponding to its relative major scale by 9 semitones (see Balzano, 1982). This allows a crude representation of the simpler common modes: Dorian is 2, Lydian 5, etc)
* *tempo:* Currently applicable tempo in bpm.
* *pulses:* Number of beats/pulses/tactus units in a bar (essentially the numerator of the time signature).
* *barlength:* Basic time units (ticks) in a bar, based on the timebase and the denominator of the time signature
* *deltast:* Gap between last note and its predecessor (returns 0 for first note).
* *bioi:* Basic Inter Onset Interval between ultimate and penultimate onsets (returns 0 for first note).
* *phrase:* 1 if event begins a phrase, -1 if it ends a phrase. Otherwise 0.

_Additional viewpoints (since Pearce, 2005)_

*  *mpitch:* Meredith's morphetic pitch - count of name-notes (white notes) up or down from middle C = 35
*  *accidental:* Inflection of name note, so 0 for a natural, 1 for a single sharp, 2 for a double sharp, -1 for a flat and so on. 
*  *dyn:* (dynamics): ppppp = -11; pppp = -9; ppp = -7; pp = -5; p = -3; mp = -1; mf = 1; f = 3; ff = 5; fff = 7; ffff = 9; fffff = 11
*  *voice:* voice number in a score (voice 1 assumed to be the monody)
*  *ornament:* note ornaments (0 = no ornament; 1 = accacciatura; 2 = mordent; 3 = trill)
*  *comma:* 0 = no comma; 1 = comma (breath mark)
*  *articulation:* 0 = no articulation mark; 1 = staccato; 2 = staccatissimo; 3 = sforzando; 4 = marcato

_Additional basic viewpoint for harmony_

When the <code>:texture</code> parameter is set to <code>:harmony</code>, the basic viewpoints onset, dur, keysig, mode, tempo, pulses and barlength are defined over harmonic slices, and the following additional basic viewpoint is available:

* *h-cpitch:* Chromatic pitches in the harmonic slice, in ascending order.

# Derived Viewpoints 

## Primitive derived viewpoints 

* *ioi:* (onset) - Like bioi, though giving +undefined+ for the first event in a sequence.
* *posinbar:* (onset) - Time offset from beginning of bar.
* *dur-ratio:*  (dur) - Duration of last / duration of previous
* *referent:* (keysig) - Chromatic interval of tonic from C (e.g. C major gives 0, F minor gives 5, F major also 5, Bb minor 10). Necessary for deriving scale degree.
* *cpint:*  (cpitch) - Chromatic pitch interval
* *contour:*  (cpitch) - -1 for a descending interval, 0 unison, 1 ascending (equivalent to d, r and u respectively in [http://en.wikipedia.org/wiki/Parsons_code  Parson&rsquo;s code]).
* *cpitch-class:*  (cpitch) - cpitch modulo 12 (so C = 0, D = 2, etc.)
* *cpcint:*  (cpitch) - equivalent to cpint modulo 12 (so both perfect unison and perfect octave = 0), but _preserving sign_, so ascending and descending intervals are still discriminated. (This was originally calculated as cpcint-size and then redefined when cpcint-size was added, making it consistent with cpint.)
* *cpintfref:* (cpitch) - Chromatic interval from tonic (0 = tonic, 4 mediant, 7 dominant, etc.)
* *cpintfip:*  (cpitch) - Chromatic interval from first event in piece.
* *cpintfiph:*  (cpitch) - Chromatic interval from first event in phrase.
* *cpintfib:*  (cpitch) - Chromatic interval from event at time 0 in bar (+undefined+ if event is itself at time 0 or if there is nothing at time 0).
* *inscale:* (cpitch) - Returns 1 if event would not require an accidental as a result of the prevailing key signature and 0 if it would (i.e. in A minor, members of the set {A, B, C, D, E, F, G} return true, with all others, including the leading note returning 0).

_Additional viewpoints (not in Pearce 2005)_

* *ioi-ratio:* (onset) - ioi divided by the previous ioi (requires at least 3 events).
* *ioi-contour* (onset) - whether ioi get larger, smaller or stays the same between consecutive events
* *metaccent* (onset) - metrical accent (5 = downbeat, smaller integers fall on weaker metrical beats)
* *bioi-ratio:* (bioi) - bioi divided by the previous ioi (requires at least 3 events).
* *bioi-contour:* (bioi) - whether bioi gets larger, smaller or stays the same between consecutive events
* *lphrase:*  (phrase) - I _think_ that this finds the duration of the preceding phrase iff the last event in the sequence is at a phrase boundary.
* *cpint-size:* (cpitch) - Absolute value for <code>cpint</code> (not to be confused with <code>pint-size</code>, which is 20fl.oz.)
* *newcontour:* (cpitch) - Returns 1 if contour is unchanged from preceding contour, 0 if it is different.
* *cpcint-size:* (cpitch) - Absolute value for cpcint.
* *cpcint-2:*  (cpitch) - cpcint-size modulo 2. Just because.
* *cpcint-3:*  (cpitch) - cpcint-size modulo 3.
* *cpcint-4:*  (cpitch) - cpcint-size modulo 4.
* *cpcint-5:*  (cpitch) - cpcint-size modulo 5.
* *cpcint-6:*  (cpitch) - cpcint-size modulo 6.
* *octave:* (cpitch) - Octave number, where middle C (and the 11 notes above) is 5 (based on chromatic pitch)
* *tessitura:*: (cpitch) Based on pitch tessitura of the Soprano voice of the Bach chorales (see Pearce, 2005, p. 206). 0 if more than one standard deviation below the mean pitch (F# above middle C), 2 if more than one standard deviation above the mean pitch (the D above middle C) and 2 if between these pitches.
* *mpitch-class:* (mpitch) 0-7, representing the diatonic pitch set.

_Viewpoints based on the Implication Realisation model (Narmour, 1990; Krumhansl, 1995; Schellenberg, 1996)_

* *registral-direction:*  (cpitch) Is a large (>= perfect fifth) jump followed by a direction change? Is a small (<= perfect fourth) jump followed by a move in the same direction? If the answer to either is yes, return 1, otherwise 0. (N.B. a tritone move is undefined, I think because it isn't really relevant to the theory - the movement after a tritone is almost always to resolve a harmonic issue. Also, since this is based on chromatic intervals, despite my use of diatonic ones in the description, a diminished fifth and an augmented fourth would look the same).
* *intervallic-difference:* (cpitch) Is a large jump followed by a smaller (3 semitones smaller if in the same direction or 2 semitones if reversing the direction) jump? Is a small jump followed by a similar interval? I think this returns 1 in these cases, and 0 otherwise. I could be wrong.
* *registral-return:*  (cpitch) If the last three notes form a move away from and then back to a pitch returns 3. If the returned to pitch is only a semitone away, returns 2, if a tone returns 1. Otherwise returns 0. The pitch contour must be an arch (\/ or /\), with a rising or falling contour or with any pitch repeated, this returns 0.
* *proximity:* (cpitch) 6 minus the number of semitones in the last interval: 0 if the last interval is a tritone or greater; 1 for a perfect fourth; 4 for a tone; 6 for a unison.
* *closure:*  (cpitch) Also based on the shape defined by the last 3 notes. Scores 1 point for a change of direction, 1 point for an interval that is more than a tone smaller than the preceding one (so score can be 0, 1, 2)

_Additional viewpoints for harmony_

These viewpoints are intended for use with <code>:texture :harmony</code>.

_Harrison (2019, chs. 2, 4)_

* *pi-chord:* (h-cpitch) - Chromatic pitches in a chord, in ascending order.
* *pi-chord-type:* (h-cpitch) - pi-chord relative to the bass note.

_Pitch-class viewpoints_

* *h-cpitch-class:* (h-cpitch) - Harmonic pitch classes (h-cpitch modulo 12).
* *pc-chord:* (h-cpitch) - Pitch-class chord with the bass note specified and duplicate pitch classes removed.
* *pc-chord-type:* (h-cpitch) - pc-chord relative to the bass note (mod 12), in ascending order. This is equivalent to <code>pc-set-rel-bass</code>.
* *pc-chord-rel-prev-bass:* (h-cpitch) - pc-chord relative to the previous bass note (mod 12).

_Pitch-class set viewpoints_

* *pc-set:* (h-cpitch) - Pitch-class set with duplicate pitch classes removed, in ascending order.
* *pc-set-type:* (h-cpitch) - Normal form of the pitch-class set, expressed relative to its first element.
* *pc-set-rel-bass:* (h-cpitch) - pc-set relative to the bass note (equivalent to pc-chord-type; called <code>vintcc</code> by Sears et al., 2018, 2019).
* *pc-set-rel-prev-bass:* (h-cpitch) - pc-set relative to the previous bass note (mod 12).
* *pc-set-rel-root:* (h-cpitch) - pc-set relative to the chord root (mod 12).

_Bass viewpoints_

* *bass-pc:* (h-cpitch) - Bass pitch class of the chord.
* *bass-int:* (h-cpitch) - Interval between the current and previous bass pitch classes (mod 12).
* *bass-pc-rel-root:* (h-cpitch) - Bass pitch class relative to the chord root (mod 12).

_Root viewpoints_

* *root-pc:* (h-cpitch) - Root pitch class of the chord, using Parncutt's model.
* *root-int:* (h-cpitch) - Interval between the current and previous root pitch classes (mod 12).
* *parn88-root:* (h-cpitch) - Root pitch class of the chord, using Parncutt's (1988) root-finding model.

_Scale degree viewpoints_

* *csdc:* (h-cpitch) - Chromatic scale degree combination, with doublings removed (corresponding to sd-chord in Figure 4.4).
* *sd-set:* (h-cpitch) - Pitch-class set expressed as scale degrees relative to the prevailing tonic.
* *bass-sd:* (h-cpitch) - Bass pitch class expressed as a scale degree relative to the prevailing tonic.
* *root-sd:* (h-cpitch) - Chord root expressed as a scale degree relative to the prevailing tonic.

_Sequential identity viewpoints_

* *pi-chord-identity:* (h-cpitch) - Boolean indicating whether the chromatic pitches of the last two chords are identical.
* *pc-chord-identity:* (h-cpitch) - Boolean indicating whether the pitch-class chords of the last two harmonic events are identical.
* *pc-set-identity:* (h-cpitch) - Boolean indicating whether the pitch-class sets of the last two harmonic events are identical.

_Sears et al. (2018, 2019)_

* *vintcc:* (h-cpitch) - Vertical interval class combination from the lowest note, with doublings removed.

_General Chord Type viewpoints (Giannis & Cambouropoulos, 2021)_

* *gct-root:* (h-cpitch) - Root of the General Chord Type representation.
* *gct-chord-type:* (h-cpitch) - Chord type of the General Chord Type representation.
* *gct:* (h-cpitch) - General Chord Type representation of the chord.

## Test viewpoints 

So called because they return a Boolean value testing whether a condition is satisfied at a particular point in a melody:

* *fib* (onset): First In Bar (is this the first note in the current bar?)
* *crotchet* (onset): is this note on a crotchet pulse?
* *tactus* (onset): is this note on tactus pulse?
* *fiph* (phrase): is this note the first in a phrase?
* *liph* (phrase): is this note the last in a phrase?

## Threaded viewpoints 

So called because they return the value of any viewpoint at locations defined by a test viewpoint (and are undefined wherever the test viewpoint is false)

* *thr-cpint-fib* (cpitch onset): cpint % fib
* *thr-cpint-fiph* (cpitch onset): cpint % fiph
* *thr-cpint-liph* (cpitch onset): cpint % liph
* *thr-cpint-crotchet* (cpitch onset): cpint % crotchet
* *thr-cpint-tactus* (cpitch onset): cpint % tactus
* *thr-cpintfref-liph* (cpitch onset): cpintfref % liph
* *thr-cpintfref-fib* (cpitch onset): cpintfref % fib
* *thr-cpint_cpintfref-liph* (cpitch onset): (cpint % cpintfref) % liph
* *thr-cpint_cpintfref-fib* (cpitch onset): (cpint % cpintfref) % fib

## Linked viewpoints 

Any viewpoints, basic or derived, may be linked into product type whose domain (or alphabet) is the Cartesian product of the domains of the component viewpoints. Pearce (2005) only considered a fixed collection of links between two component (basic or primitive derived) viewpoints but a link may contain any number of component viewpoints.
