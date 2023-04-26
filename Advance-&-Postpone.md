Advance & Postpone both rely on the memory states calculated by the FSRS4Anki scheduler/rescheduling.

They calculate the interval according to stability stored in the custom data field of the card and the requested retention stored in the custom scheduling code. The formula is `Interval = Stability * Ln(Retention) / Ln(0.9)`.

For details, please see the code：https://github.com/open-spaced-repetition/fsrs4anki-helper/blob/main/advance.py and https://github.com/open-spaced-repetition/fsrs4anki-helper/blob/main/postpone.py