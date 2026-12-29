# TensorPass AI Connect — Customer Troubleshooting Guide

## Introduction

This guide helps users and website owners troubleshoot common issues when using TensorPass AI Connect.

It is an independent portfolio document based on hands-on testing and product exploration, not official TensorPass documentation.

## 1. TensorPass Could Not Be Reached

**Reported issue:**

The chatbot displays a connectivity error when submitting a question.

**Possible causes:**

- Internet connectivity problems
- Unsupported local file environment
- Browser restrictions
- Temporary service unavailability

**Troubleshooting steps:**

1. Check your internet connection.
2. Refresh the website and retry.
3. Confirm that the website is running through a supported web environment.
4. If developing locally, try a localhost web server or a hosted HTTPS website.
5. Check the browser console for errors if the issue persists.

**Sample customer response:**

I'm sorry you're experiencing difficulty connecting to the AI assistant. Please check your internet connection, refresh the page and try again. If the issue continues, please share the website URL, browser version and a screenshot of the error so we can investigate further.

## 2. Free Answers Have Been Exhausted

**Reported issue:**

The chatbot asks the user to connect an account after several questions.

**Explanation:**

Free answers are limited and subject to availability. Reaching the free answer limit does not necessarily indicate a technical problem.

**Sample customer response:**

You've reached the available free answer limit for this website. To continue, please select one of the supported account connection options displayed in the chat window. Availability and usage limits depend on the selected account or provider.

## 3. The Chatbot Does Not Know My Order Status

**Reported issue:**

A customer provides an order number, but the chatbot cannot locate the parcel.

**Explanation:**

An AI chatbot cannot retrieve live order information unless it has access to an appropriate order management or tracking integration.

**Sample customer response:**

I understand you'd like an update on your delivery. This assistant does not currently have access to live order information. Please check the tracking link in your dispatch email or contact the store's customer support team for an order-specific update.

## 4. The AI Chatbot Is Not Appearing

**Troubleshooting steps for website owners:**

1. Confirm that the AI Connect SDK script has been added correctly.
2. Check that the chatbot component is present in the HTML.
3. Verify the site key configuration where applicable.
4. Check the browser console for script-loading errors.
5. Confirm that the latest website changes have been deployed.

## 5. Reporting an Issue to the Engineering Team

When escalating an unresolved problem, collect the following information:

- Clear issue title
- Website URL
- Browser and operating system
- SDK version, if available
- Steps to reproduce
- Expected behaviour
- Actual behaviour
- Error messages
- Relevant screenshots
- Troubleshooting already performed

Never request passwords, authentication tokens, private API keys, payment card details or one-time passwords.

## 6. Customer Support Principles

- Acknowledge the customer's concern.
- Use clear and friendly language.
- Provide actionable troubleshooting steps.
- Avoid unsupported assumptions.
- Reproduce problems before reporting them.
- Communicate product limitations transparently.
- Escalate unresolved technical problems appropriately.

## Official Resources

- Documentation: https://tensorpass.app/docs
- GitHub repository: https://github.com/tensorpass/aiconnect
- Site key documentation: https://tensorpass.app/docs/quickstart/site-key

## Author

Meraj Khan

Created as part of my Support Specialist application to TensorPass.
