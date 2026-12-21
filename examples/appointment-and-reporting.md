# Example: Appointment reminders and a weekly WhatsApp report

All data is fictional. A clinic wants to confirm appointments and understand delivery. Do not include diagnosis, procedure, or other sensitive details.

## Draft for review

**Appointment reminder**: “Hi {{1}}, a reminder from {{2}}: you have an appointment on {{3}} at {{4}}. Reply if you need to reschedule.”

- Samples: Alex, Example Clinic, May 12, 14:30. Verify the timezone used to populate the time.
- Likely utility if it refers to an appointment the recipient actually booked and contains no promotion. An operator should confirm consent and the template’s active approval status.
- If the appointment is cancelled or the recipient opted out of this channel, suppress this send and verify the appropriate alternative contact path.
- Handle a promo separately, as a marketing template for an eligible audience. Do not add an offer to this reminder.

## Weekly readout

Synthetic counts: 625 accepted submissions, 600 sent, 570 delivered, 171 marked read, 36 replies. There were 18 qualifying conversations linked to those replies in the CRM.

- Delivery rate on sent messages: 570 ÷ 600 = 95.0%. Do not call the 25-message gap between accepted and sent failures without status evidence.
- Observed read rate on delivered messages: 171 ÷ 570 = 30.0%, not a complete readership measure.
- Qualified conversations: 18. Do not express this as a unique-contact conversion rate without deduping the message-to-conversation join.
- Compare by template and sender over the same time zone and observation window; use exports with a consistent reporting cutoff.

No live templates were created or messages sent.
