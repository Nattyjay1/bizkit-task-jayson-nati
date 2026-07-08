\##One fix explained



I fixed the double-booking problem. Before, the app did not properly check if the new booking dates were already covered by another booking. I changed the date check so the app can now block bookings that overlap with an existing booking.



\##Failure example



The Canon DSLR Camera was already booked from 2026-01-10 to 2026-01-15. Before the fix, a new booking from 2026-01-05 to 2026-01-12 was still accepted even though the dates overlapped. After the fix, that booking is now blocked.



\##AI use



I used ChatGPT to help me understand the task, check the possible problems, and make test examples. I still reviewed the code myself, tested the app, and made sure I understood the changes before submitting.

