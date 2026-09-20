# Hungarian Dialogue Typography & Communication Registers
# Dialógus-tipográfia és kommunikációs regiszterek

This reference standardizes classical literary speech typography, forms of address, and modern digital communication conventions in Hungarian prose.

---

## 1. Speech Punctuation & Typography
## Beszédközpontozás és tipográfia

In Hungarian literary prose, dialogue is opened with an en-dash (`–`), followed by a space. Each change of speaker requires a new paragraph. English-style quotation marks (`"..."`) are not used for dialogue.

### Standard Patterns:

```text
– Hol a kulcs? – kérdezte Nóra.
– Nálam – felelte Áron.
– A kulcs – mondta Nóra – tegnap még a fiókban volt.
– Rendben. – Áron letette a csészét. – Megkeresem.
```

### Syntactical Rules:

1. **Declarative Sentence Before Speech Tag:**
   The closing period is **omitted** before speech verbs (*mondta, felelte, kérdezte, tette hozzá*), and the tag starts with a **lowercase** letter:
   - *Correct:* `– Nálam – felelte Áron.`
   - *Incorrect:* `– Nálam. – felelte Áron.`
2. **Question and Exclamation Marks:**
   `?` and `!` are preserved before the closing dash, followed by a **lowercase** speech tag:
   - *Correct:* `– Megtaláltad? – kérdezte a férfi.`
   - *Correct:* `– Vigyázz a lépcsőn! – kiáltott utána Nóra.`
3. **Action Beats (Cselekvési mondatok):**
   If the text between dashes is an independent action sentence rather than a speech verb, the spoken line ends with a period, the action starts with an **uppercase** letter and ends with a period:
   - *Correct:* `– Rendben. – Áron letette a csészét. – Megkeresem.`
   - *Incorrect:* `– Rendben – Áron letette a csészét – megkeresem.`
4. **Divided Sentence (Közbevetés egyetlen mondatban):**
   If the speech tag interrupts a single clause, the continuation remains lowercase:
   - *Correct:* `– A csomagot – mondta Nóra – még ma este fel kell adni.`
   If the grammar requires a comma at the interruption point (e.g. clause boundary), the comma is placed strictly after the closing second dash (AkH. 260):
   - *Correct:* `– Bár hideg van – tette hozzá Áron –, a szobában még meleg a kályha.`
   - *Incorrect:* `– Bár hideg van, – tette hozzá Áron, – a szobában még meleg a kályha.`
5. **Direct Speech Interruption (Megszakítás):**
   When a speaker is cut off mid-word or mid-sentence, use an unspaced dash without a period:
   - *Correct:* `– Ha legalább egyszer megpróbálnád megérteni, hogy nem azért mentem–`
   - `– Pontosan tudom, miért mentél oda – vágott közbe Károly.`
6. **Inner Quotation & Written Texts:**
   Use lower-upper Hungarian quotation marks (`„…”`):
   - *Example:* `– Az állt a levélben: „péntek délig várjuk a jelentkezést”, de már csütörtök este van.`

---

## 2. Directional & Situational Address
## Megszólítási rétegek és irányultság

Hungarian address reflects social hierarchy, intimacy, institution, and power. It is directional (A addressing B is tracked separately from B addressing A):

### T/V Distinction (Tegezés vs. Magázás):
- **Tegezés (Informal / Intimate):** Normal among peers, friends, family, modern colleagues. In historical contexts, switching to *tegezés* is a consequential, irreversible step.
- **Magázás (Formal / Distant):**
  - **Ön:** Formal, institutional, polite, neutral, urban (official letters, medical/legal dialogue, respectful distance).
  - **Maga:** Direct, personal formal address. Can express warmth and dignity, but also condescension or sharp boundary drawing depending on intonation and power balance.
- **Asymmetric Address (Aszimmetria):**
  - Teacher to pupil / Master to servant: *te* or direct command.
  - Pupil to teacher / Servant to master: third-person indirect title (`„A tanár úr kérte a dolgozatot?”`, `„A méltóságos úr parancsol teát?”`).
  - Reverting from tegezés to magázás in a private relationship is a catastrophic break or severe rebuke.

---

## 3. Modern Digital Communication in Prose
## Modern digitális kommunikáció (SMS, cset, email, telefon)

Modern fiction requires integrating screen text without breaking literary rhythm.

### 1. Instant Messaging (SMS, WhatsApp, Signal):
- **Formatting:** Use indented, italicized blocks.
- **The Period Rule:** In modern chat, ending a message with a period signifies coldness, anger, or passive-aggressive closure. Unpunctuated sentences reflect natural streaming speech.
- **Asynchronous Tension:** Dramatize typing indicators (`gépel...`) and read receipts (`Látta: 23:14`).

*Example:*
> *Dániel a kijelzőt nézte. A név alatt megjelent a zöld pont, majd felvillant a felirat:*
> *`Anna gépel...`*
> *A három szürke pötty tíz másodpercig pulzált, aztán eltűnt. Dániel lefordította a telefont az asztalra, de két másodperc múlva a készülék megremegett a fán:*
> *`– fent vagy még`*
> *Nem tett kérdőjelet. Dániel feloldotta a képernyőt, de nem válaszolt: megvárta, míg kékre vált az olvasási ikon.*

### 2. Telephone Conventions:
- **Half-Duplex (Féloldalas telefonhívás):** Tracking only one character's voice and physical tension. The other side is inferred from pauses and reactions.
- **Acoustic Realism:** Metallic distortion, speakerphone echo, latency, background traffic, and mute button anxiety.

---

## 4. Name Suffixation & Morphology
## Nevek és idegen szavak helyes ragozása

- **Direct Attachment for Vowel Endings:** Vowels lengthen predictably: `Lili` -> `Lilinek`, `Lilié`; `Thora` -> `Thorát`.
- **Silent Final Letters (Néma végbetűk):** Use a hyphen, assimilating `-val/-vel` based on pronunciation:
  - `Bourne` [born] -> `Bourne-nal`
  - `Molière` [moliér] -> `Molière-rel`
- **Pronounced Consonant Endings (Kiejtett mássalhangzók):** Direct attachment with assimilation:
  - `Bell` -> `Bell-lel`
  - `Anor` -> `Anorral`

---

## 5. Automated Mechanical Linter & Word Count Definition
## Gépi ellenőrzés és magyar szószámlálás

To eliminate platform differences and formatting regressions, automated linting must follow these specifications:

### 1. Accurate Hungarian Word Counting (Szószámlálási algoritmus):
Standard whitespace split (`text.split()`) is inaccurate because it counts standalone em-dashes (`–`) as words, inflating word counts by 5–10%.
- **Correct Spoken Word Extraction Regex:**
  ```python
  import re
  # Strip headers (#...) and scene dividers (* * *) before counting:
  spoken_text = '\\n'.join(line for line in text.splitlines() if not line.startswith('#') and line.strip() != '* * *')
  words = len(re.findall(r'\\b\\w+(?:[’–-]\\w+)*\\b', spoken_text))
  ```
  This correctly counts hyphenated and apostrophe-suffixed Hungarian compounds while excluding dialogue punctuation.

### 2. File-Ending & Whitespace Hygiene:
- Every markdown file must terminate with exactly **one** newline character (`\\n`).
- Trailing whitespace on individual lines must be stripped to satisfy strict repository hooks (`git diff --check`).
- On Windows systems, console encoding must be configured (`sys.stdout.reconfigure(encoding="utf-8")`) to prevent `UnicodeEncodeError` when reporting Hungarian accented characters.
