# Brief: Rumbo (carpool between coworkers, local test server)

Read AGENT_BRIEF.md first: its tools, rules and final report all apply, except the
budget (about 45 actions here) and the account.

- The app talks to a development server on the test machine, with made-up people,
  trips and money. Nothing here is real. No e-mail is sent.
- Sign in with the e-mail `ana.torres@grupo1.test` and the code `123456`. Do not use
  your persona's address: only this account has a workplace, trips and a balance.
  If the app offers a protection code, choose "Not now" ("Ahora no").
- Ignore the account part of your persona's goal. Your goal instead, as your persona:
  you are Ana, a passenger who needs a ride to work.
  1. Sign in and look at the home screen.
  2. Find a trip to work on a coming weekday and open its details: is the price, the
     time, the driver and the pickup clear before you ask?
  3. Ask for a seat. Nobody plays the driver, so the request stays pending: that is
     expected, not a bug. Check that the app says so clearly.
  4. Find that request again in your trips. Open the chat if the app allows it, and
     send one short, polite test message.
  5. Open the wallet: does the balance match what you asked for?
  6. Cancel the request, then check that the trip and the balance say so.
- Also try, if the budget allows: a search with no trips, and one text field with wrong input.
- Out of scope: card payments, push notifications, the admin panel, deleting the
  account, and reporting or blocking a person.
- Slow or missing map pictures come from the test network: report them only if the
  rest of the screen breaks.
- Write the report files by action 45 at the latest, even if some steps are left.
  Say which ones. Write a first version of both files after step 3, then update it.
