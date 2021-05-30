# What Makes Transliteration of the 6<sup>th</sup> Order Challenging

While Ethiopic writing tracks better than most languages with the spoken form of the language, a well-known shortcoming is observed in the 6th order syllographs (e.g. ህ, ል, ሕ, ም...). The sixth order letters are understood to have a latent vowel aspect that may materialize in speech and the letter is realized as a true syllable. The same letter, in another word, or in another position within the same word, may instead be realized only as a consonant. The reader, having familiarity with the language of the text and the rules of its phonology will know how to vocalize both familiar and unfamiliar words correctly. In transliteration, it is left at the author's discretion to render a vowel, or not in a target writing sytem.

The absence of any indication of consonant gemination (aka _doubling_ or _stressing_) is another well-known deficiency in Ethiopic writing conventions.  Again the reader is left to decode the correct vocalization from context and an innate understanding of phonology rules. Intransliteration, it is again left to the author's discretion to indicate gemination, which is usually done by letter doubling.  _(Footnote: The consonant stress can change the meaning of a word significantly, and the ambiguity in the written form is a device used to allude to alternative meanings in the qǝné practice.)_

Transliteration software rarely, if ever, has any encoded awareness of phonology rules and will simply convert written symbols following a tabular style mapping. To produce better quality automatic transliteration, requiring less human review and correction, the following sections present separate approaches that rely on word patterns, and phonetically marked words, thus avoiding the need to encode complex phonology rules in transliteration software.



## Positional Rules

 * **Initial Rule:** A sixth-order letter at the start of a word _**will**_ be voiced.
 * **Medial Rule 1:** A sixth-order letter in a medial position _**may**_ be voiced.
 * **Medial Rule 2:** A sixth-order letter in a medial position, followed by the _**same**_ sixth-order letter, _**will**_ be voiced.
 * **Medial Rule 3:** A sixth-order letter in a medial position, that is geminated, _**will**_ be voiced.
 * **Terminal Rule:** A sixth-order letter at the end of a word _**will not**_ be voiced.

**Examples:**
* መኮንን ⇨ mäkonǝn
* ምልክት ⇨ mǝlǝkǝt
* ትምህርት ⇨ tǝmǝhǝrǝt

## Marked Voice - ላላ
A linguistic mark, ላላ ("Lala", but also referred to as "ልል" or "Lǝl") has been used by some linguists to indicate the voicing of the sixth-order vowel.  The mark has also been used to indicate vowel length for the non-Semitic languages of Ethiopia.  We can employ the symbol to mark the sixth-order letters in words that should have their vowel vocalized.

* <span style="font-family:Abyssinica SIL">ት፞ምህ፞ርት</span> ⇨ tǝmhǝrt 
however, since we know from the positional rule that the first letter must be voiced, we can simplify the marked form as: <span style="font-family:Abyssinica SIL">ትምህ፞ርት</span>


## Geminated - ጥብቅ

Some authors, most notably Haddis Alemayehu, have

* A geminated sixth-order letter is also voiced.
  * _Except_ in the terminal position in keeping with the Positional Terminal Rule.

* መኰን፟ንና፟ ⇨ mäkʷännǝnǝnna

## Pre-Emptive Transcription