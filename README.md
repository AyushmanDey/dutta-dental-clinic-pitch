# Dutta Dental Clinic: proposal and demo

The initial proposal website, and a clickable demo of a personalized patient management web app. By Ayushman Dey, Third Peak Solutions.

**This is a demo, not the real system.** All patients, prices and inventory are made up. There is no login, database or backup, and WhatsApp booking is simulated. Do not enter real patient details.

## What you can try in the demo

- Add a treatment to a patient and see it join the same bill
- Change a price and watch the total update
- Edit a report, sign it off and see it lock
- Update the inventory
- Book a visit in the simulated WhatsApp chat (later phase)

## Links

- Proposal website: https://dutta-dental-demo.netlify.app
- Initial Demo Draft 1: https://dutta-dental-demo.netlify.app/demo/
- Proposal as PDF: [initial-proposal.pdf](initial-proposal.pdf)

## Run it

Open `index.html` in a browser, or run `python3 -m http.server` in this folder. There is no build step. A refresh resets the demo.

## Files

- `index.html`, `pitch.css`: the proposal website
- `demo/`: the demo app (sample data and behaviour are in `demo/app.js`)
- `initial-proposal.pdf`: the phone version of the proposal
- `netlify.toml`: hosting settings
