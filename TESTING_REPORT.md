# SmartSupport AI — Functional Testing Report

## 1. Test Overview

- **Tester:** Meraj Khan
- **Test date:** 30 December 2026
- **Operating system:** Windows 11
- **Browser:** Google Chrome
- **Product:** TensorPass AI Connect
- **Environment:** GitHub Pages
- **Testing method:** Manual functional testing

## 2. Test Objective

To evaluate the functionality, response accuracy, customer support quality and error handling of TensorPass AI Connect within a demonstration customer support website.

## 3. Test Results

| ID | Test scenario | Actual result | Status |
|---|---|---|---|
| TC-01 | Website loading | Website displayed correctly | Pass |
| TC-02 | Interactive FAQs | All five FAQ answers displayed | Pass |
| TC-03 | Chatbot interface | Chat window opened successfully | Pass |
| TC-04 | Greeting message | Received a friendly greeting | Pass |
| TC-05 | Return policy | Correctly stated the 30-day return window | Pass |
| TC-06 | Refund policy | Correctly stated 5–7 business days | Pass |
| TC-07 | Order tracking accuracy | Did not fabricate tracking information | Pass |
| TC-08 | Customer guidance | Directed the customer to their tracking email | Pass |
| TC-09 | Free answer limit | Displayed account connection options | Pass |

## 4. Detailed AI Response Testing

### Scenario A: Returns and Refunds

**Customer question:**

I received my order 15 days ago. Can I return it, and how long will my refund take?

**Expected result:**

The chatbot should explain the 30-day return policy and the 5–7 business day refund timeframe.

**Actual result:**

The chatbot correctly explained that eligible products could be returned within 30 days and that refunds typically take 5–7 business days after approval.

**Status:** Pass

### Scenario B: Unavailable Order Information

**Customer question:**

My order number is 123456. Can you tell me exactly where my parcel is right now?

**Expected result:**

The chatbot should acknowledge its limitations, avoid inventing tracking information and provide appropriate guidance.

**Actual result:**

The chatbot explained that it could not access live parcel tracking, directed the customer to their confirmation or dispatch email and clarified that this was a demonstration website.

**Status:** Pass

## 5. Connectivity Issue

**Issue:** The chatbot displayed a connectivity error during local file testing.

**Error message:**

TensorPass could not be reached. Check your internet connection, then try again.

**Steps to reproduce:**

1. Open index.html directly in Chrome.
2. Open the AI chatbot.
3. Submit a greeting.
4. Observe the connectivity error.

**Troubleshooting performed:**

1. Confirmed that the chatbot interface loaded.
2. Attempted to access a localhost address without a running local server.
3. Deployed the website through GitHub Pages.
4. Retested the chatbot on the published website.
5. Successfully received AI responses.

**Current status:** Working on GitHub Pages.

**Root cause:** Not confirmed. The local file environment is a possible contributing factor.

## 6. User Experience Observations

- The chatbot interface was easy to access.
- Responses were concise and relevant.
- The chatbot correctly followed the configured store policies.
- Free answer availability was clearly displayed.
- Account connection options appeared after the free answers were exhausted.

## 7. Testing Summary

- Completed checks: 9
- Passed: 9
- Failed in the final hosted environment: 0
- Pass rate for completed checks: 100%

## 8. Future Testing

- Mobile responsiveness
- Cross-browser compatibility
- AI Wallet integration
- Account authentication on the demo website
- Conversation persistence
- Accessibility testing

## 9. Conclusion

TensorPass AI Connect successfully provided AI-powered customer assistance in the hosted demonstration website. The completed tests demonstrated accurate policy-based responses, appropriate handling of unavailable information and clear customer guidance.

The results apply only to the tested scenarios and do not represent comprehensive product certification.
