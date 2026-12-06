# Claim Registration Acceptance Criteria

## Basic claim initiation by policy number

- Given an active policy and valid incident date, when the customer submits the policy number, then a claim draft is created.
- Given the policy is inactive or does not belong to the customer, when the customer submits it, then the portal rejects the request and shows a validation message.

## Incident type and details capture

- Given a claim draft exists, when the customer selects an incident type and enters time and location, then the details are saved to the draft.
- Given a required incident field is empty, when the customer continues, then the portal identifies the missing field and does not save incomplete details.

## Third-party and witness details capture

- Given a claim draft exists, when the customer enters valid third-party or witness details, then the details are attached to the claim.
- Given a phone number is malformed, when the customer submits the form, then validation fails and the claim remains editable.

## Review and confirm claim submission

- Given all required claim details are valid, when the customer confirms the summary, then the claim is submitted and receives a reference.
- Given required details are missing, when the customer confirms, then submission is blocked and the missing sections are listed.
