# One slot, two bookings

**A ten-minute software interview exercise**  ·  Concurrency, retries and tests

A sports hall has one court available at 6 pm. Two friends use separate phones to book it at the same time. Both screens show a confirmation. The hall now has two confirmed reservations for the same slot.

## Candidate brief

1. **Two minutes.** Draw the operations that could have led to both bookings. Give the two phones separate timelines.
2. **Three minutes.** Specify a concurrency test that reproduces the result reliably. Say exactly what you would assert about the stored bookings and what each caller would see.
3. **Three minutes.** Change the story. One person booked the court, the network interrupted the response and the same request arrived again. What should happen this time?
4. **Two minutes.** Explain to the manager why disabling the button on the first phone would leave the original problem unsolved.

Stop here if you are practising alone. Say your answer out loud before reading the worked version.

<details>
<summary>Worked answer and interviewer checks</summary>

### What can go wrong

Both calls can read “free” before either writes its booking. Each makes a decision from a view that is already out of date when it writes. Blocking a second tap on one phone has no effect on the second phone.

### A test that distinguishes the cases

For a fixed time slot, start two independent requests with different booking IDs. In the faulty version, synchronise them after both have read availability and before either inserts. This removes the guesswork of adding a sleep. Assert that the bug produced two confirmed rows.

For the repaired version, start the requests together against a real test database without a barrier inside a lock. Enforce one confirmed booking per court and slot at the storage layer. Expect one confirmation, one clear conflict and one confirmed row. Either caller can win. Check that the losing caller did not receive a confirmation message.

Now run the *same* booking request again after a simulated lost reply. Save a request identifier with its outcome atomically so the same caller can recover the original result. A retry with the same input should return the original booking ID. Confirm there is still one booking and one confirmation message. Reject reuse of the same request identifier for different booking details.

### A harder follow-up

What changes if bookings can start at any minute and run for any length of time? Equal start times are only one way to overlap. Ask the candidate for a test involving a partial overlap and a second test where one booking starts exactly as another ends.

</details>

## Turn your own project into an interview answer

Choose a bug you actually fixed. State the symptom, show the smallest test that exposed it and explain what you checked after the fix. If you only planned a test, describe it as a design exercise.

[Practise a one-minute example for a behavioural interview](https://offladder.com/answers/behavioral-interview-questions?utm_source=github&utm_medium=referral&utm_campaign=interview#job-practice)
