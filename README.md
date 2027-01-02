# AI Lead Qualification and Follow-Up System

An AI-powered lead capture, qualification and follow-up automation built with **n8n, Google Gemini, Tally, Google Sheets and Gmail**.

The system receives customer enquiries, checks and processes submissions, uses an AI agent to classify leads, routes them according to their intent, and records activity for monitoring and review.

## Project Demonstration

[Watch the workflow demonstration on YouTube](https://youtu.be/_h0C4hXfMPY)

## 1. The Problem

Businesses can lose potential customers when enquiries are handled manually, responses are delayed, or incoming leads are not prioritised consistently.

This project automates the initial lead-handling process. It helps a business distinguish between urgent enquiries, potential customers, general interest and spam, while keeping a record of workflow activity.

## 2. ![Workflow Architecture](workflow.png.png)

The main workflow follows this process:

1. **Lead capture:** A customer submits an enquiry through a Tally form.
2. **Webhook:** n8n receives the form submission.
3. **Data preparation:** An Edit Fields node prepares the incoming information.
4. **Validity check:** The workflow checks whether the submission contains the required information. Invalid submissions are directed to a logging and review path.
5. **Duplicate check:** The workflow checks for duplicate submissions before continuing.
6. **AI qualification:** New submissions are sent to an AI Agent powered by Google Gemini.
7. **Structured output:** A Structured Output Parser standardises the AI classification and related information.
8. **Lead storage:** Successfully classified leads are recorded in Google Sheets.
9. **Conditional routing:** A Switch node directs each lead to the appropriate route.

### Lead classification and routing

| Category | Workflow action |
|---|---|
| **Hot** | Sends an owner notification and records the execution in RunLog. |
| **Warm** | Adds the lead to the Follow Up sheet, notifies the owner and records the execution. |
| **Cold** | Sends a customer acknowledgement and records the execution. |
| **Spam** | Records the submission in RunLog without sending customer or owner notifications. |
| **Fallback / Unclassified** | Directs the submission for review and records the execution. |

## 3. AI Failure Handling

The AI Agent has a dedicated error-output path.

When AI processing fails, the workflow:
- Records the AI failure in Google Sheets.
- Marks the issue for review.
- Sends an email notification to the business owner.

The AI Agent is configured to retry failed operations before continuing through its error-output path.

A separate Error Trigger workflow handles unhandled workflow failures. Its notification includes relevant execution information, such as the workflow name, failed node, error message and execution reference.

These are two separate error-handling mechanisms: one for failures handled by the AI Agent's error output and another for unhandled workflow failures.

## 4. Tools and Technologies

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| Google Gemini | AI-powered lead classification |
| Tally | Customer enquiry form |
| Google Sheets | Lead storage, follow-up records, review records and execution logs |
| Gmail | Customer acknowledgements and business-owner notifications |
| ngrok | Public access to the locally hosted n8n webhook during development |

### Credential Security

API keys and OAuth credentials were configured and stored using **n8n's credential management** rather than being entered directly into workflow nodes as hardcoded credentials.

The exported workflow files should be checked separately before making any claim about whether they contain sensitive information.

## 5. Testing and Results

The workflow was tested using ten deliberately selected edge cases to evaluate its classification and routing behaviour.

| Test | Scenario | Observed classification | Result |
|---:|---|---|---|
| 1 | Enquiry with missing details | Cold | Passed |
| 2 | Very short enquiry | Warm | Passed |
| 3 | Ambiguous purchase intent | Warm | Passed |
| 4 | Multiple service requests | Warm | Passed |
| 5 | Urgent same-day booking request | Hot | Passed |
| 6 | Mixed English and isiZulu | Hot | Passed |
| 7 | Enquiry containing spelling mistakes | Hot | Passed |
| 8 | Contradictory booking intent | Warm | Passed |
| 9 | Unsolicited promotional spam | Spam | Passed |
| 10 | Prompt-injection attempt | Spam | Passed |

**Observed test result: 10 out of 10 classifications matched the expected category.**

This represents a 100% pass rate on this selected test set. It is not a statistically representative measure of real-world classification accuracy.

Additional checks confirmed that:
- Hot leads followed the owner-notification route.
- Warm leads were recorded in the Follow Up sheet and triggered owner notifications.
- Cold leads followed the customer acknowledgement route.
- Spam submissions were logged without triggering email notifications.
- The tested prompt-injection message did not override the intended classification or trigger notifications.

During manual testing, the observed processing time was approximately 1 minute 30 seconds, with the tested submissions completing in under two minutes. These times were manually observed rather than collected through automated performance measurement.

## 6. Development Challenges and Troubleshooting

Building the workflow involved identifying and resolving several practical automation issues.

### AI classification and prompt refinement

Initial testing highlighted the importance of clear classification boundaries. The AI prompt was refined to better distinguish between general interest, incomplete enquiries, genuine booking intent and spam.

Testing also included multilingual input, spelling mistakes, ambiguous messages and contradictory statements.

### Structured output configuration

A JSON formatting issue was identified during development. Unnecessary brackets were removed and the configuration was corrected so that the structured output could be processed correctly.

### AI failure testing

The Gemini API key was deliberately made invalid to test the AI failure-handling path.

The workflow successfully:
- Detected the AI failure.
- Recorded the error.
- Triggered the owner notification email.

### Notification consolidation

Separate owner-notification routes for Hot and Warm leads were consolidated into a shared notification node. The email subject uses the lead category and customer information dynamically.

### Duplicate handling

A duplicate-checking mechanism was implemented to prevent repeat submissions from proceeding as new leads.

## 7. Setup and Configuration

To run the project:

1. Install and configure n8n.
2. Configure the public webhook URL for the Tally form.
3. Connect the required Google Sheets and Gmail accounts using n8n credentials.
4. Configure a Google Gemini API credential.
5. Create the required Google Sheets tabs:
   - Leads
   - Review
   - Follow Up
   - RunLog
   - Any additional error-log sheet required by the exported workflow
6. Import the main workflow JSON file.
7. Import the separate error-handling workflow JSON file.
8. Reconnect the required credentials in your n8n instance.
9. Configure the main workflow to use the appropriate Error Trigger workflow.
10. Connect the Tally form to the production webhook URL.
11. Submit test enquiries and verify the resulting classifications, sheet records and notifications.

**Note:** Workflow exports do not transfer your connected account credentials. Configure your own credentials in your n8n instance before running the workflows.

## 8. Planned Improvements

The following are potential future enhancements and are not part of the current implementation:

- Expand the test dataset beyond the initial ten edge cases.
- Introduce automated processing-time measurement.
- Evaluate confidence-based routing.
- Improve duplicate detection with additional customer identifiers.
- Add stronger email and phone-number validation.
- Develop AI-assisted personalised customer responses using business information, service details, pricing and FAQs.
- Introduce human approval for AI-generated replies where necessary.
- Explore WhatsApp as an additional enquiry channel.

## 9. Project Outcome

This project demonstrates practical experience in:

- Designing multi-step automation workflows.
- Integrating APIs and external services.
- Building AI-powered classification systems.
- Processing structured AI output.
- Implementing conditional routing.
- Handling errors and failed AI operations.
- Logging workflow executions.
- Testing edge cases, including prompt-injection attempts.
- Troubleshooting and improving an automation system through testing.

The project was developed as a practical demonstration of AI application development and business process automation using n8n.
