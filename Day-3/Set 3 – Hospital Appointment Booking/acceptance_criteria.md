# Booking and Cancellation Acceptance Criteria

## Search doctor by specialty and hospital branch

- Given doctors are configured for a specialty and branch, when a patient searches, then matching doctors are displayed.
- Given no doctor matches, when the search is submitted, then the patient sees a no-results message.

## Lock and confirm appointment booking

- Given a slot is available, when the patient confirms it, then the slot is reserved and a booking reference is displayed.
- Given another patient has already taken the slot, when the patient confirms it, then booking is rejected and alternative slots are shown.

## Cancel appointment with immediate slot release

- Given the patient owns an upcoming appointment, when they confirm cancellation, then the appointment becomes cancelled and the slot is released.
- Given the appointment is already cancelled, when cancellation is requested again, then no duplicate cancellation is created and the current status is shown.

## Reschedule appointment to alternative slot

- Given an upcoming appointment and an available alternative slot, when the patient confirms rescheduling, then the old slot is released and the new slot is booked.
- Given the alternative slot is unavailable, when the patient submits the change, then the original appointment remains unchanged.
