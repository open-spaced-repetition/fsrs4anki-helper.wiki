Based on the DSR model and parameters within the scheduler, the `Reschedule` feature updates the memory state by considering each card's full review history and then reschedules the review interval and due.

For each card, perform the following steps:

1. Start with the first review log (whose type is New).
2. Initialize the memory state (stability and difficulty) according to the first rating.
3. Record the card's review date.
4. Process the next review log, calculating the elapsed days since the previous review.
5. Update the memory state based on the rating, elapsed days, and the card's memory state.
6. Upon reaching the latest review log, calculate the interval according to stability and requested retention.
7. Reschedule the interval and due of the card.
8. Store the memory state in the custom data field of the card.

Meanwhile, there are many corner cases left to process.

For details, please see the code：https://github.com/open-spaced-repetition/fsrs4anki-helper/blob/main/reschedule.py