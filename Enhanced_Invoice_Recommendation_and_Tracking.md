
# Enhanced Invoice Recommendation and Tracking

## Background
The Transaction Recommendation Engine (TRE) currently recommends invoices to borrowers based on their requested amount and their GST ID. However, there's a need to enhance this functionality to ensure that previously recommended and accepted invoices are not recommended again for subsequent requests. Additionally, invoices that were recommended but not accepted should be eligible for recommendation in future finance requests.

## Objective
Enhance the Transaction Recommendation Engine (TRE) to prevent recommending previously accepted invoices and ensure eligibility of previously recommended but unaccepted invoices for future finance requests.

## Functional Requirements

### 1. Track Recommendations
Maintain a record of recommended invoices and their recommendation status (accepted/rejected) for each finance request.

### 2.Exclude Previously Accepted Invoices
Exclude invoices that have been previously recommended and accepted for finance requests by the same borrower from future recommendations.

### 3.Include Previously Unaccepted Invoices
Allow previously recommended but unaccepted invoices to be eligible for recommendation in subsequent finance requests. 
- Is the invoice rejected by the platform.
- Is the invoice rejected by Anchor Trader.
- Is the invoice rejected by the Finance Partner.

### 4.Update Recommendation Status
Update the status of recommended invoices based on borrower acceptance or rejection.
- Mark accepted invoices as ineligible for future recommendations.

### 5.Provide Recommendation History
Enable access to recommendation history, including recommendation date, borrower acceptance/rejection, and finance request details.

## Implementation Plan

### Backend Logic Enhancement
Modify the TRE backend logic to consider recommendation history when generating recommendations.

## Impact and Benefits
The enhanced TRE will optimize the request process by preventing duplicate recommendations and improving recommendation accuracy.
Borrower satisfaction will be enhanced through more tailored and efficient invoice recommendations.
The ability to track recommendation history will facilitate better decision-making and analysis of borrower behavior.

### Status to Consider for Not Recommendation
- OFFER_PLACED
- OPEN_OFFER
- AWAITING_ACCEPTANCE

### Status to Consider for Recommendation
- REQUEST_EXPIRED
- REQUEST_REJECTED (recommend to another FP)
