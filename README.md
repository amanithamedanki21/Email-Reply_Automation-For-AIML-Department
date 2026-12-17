# Email-Reply_Automation-For-AIML-Department
# AIML Department AI Email Reply Automation using n8n

An AI-powered email reply automation workflow developed for the Artificial Intelligence and Machine Learning (AIML) Department of Aditya University, Surampalem.

This workflow monitors incoming emails, understands student and parent enquiries, generates a polite and professional response using an AI Agent powered by the Anthropic Chat Model, and sends the response through Gmail.

## Project Overview

The AIML Department may receive enquiries about admissions, courses, eligibility, fees, scholarships, campus facilities, placements, faculty, and general department information. Responding manually to every email can take time.

This workflow automates the initial email-response process while maintaining a welcoming and professional communication style. The AI Agent follows a System Message that defines its role, response rules, department identity, email structure, and restrictions against inventing unverified information.

## Key Features

- Automatic detection of incoming Gmail messages
- Incoming email content passed to the AI Agent
- AI-powered understanding of student and parent enquiries
- Anthropic Chat Model integration through the n8n AI Agent
- Prompt-based response generation with department-specific instructions
- Professional, personalized, student-friendly email replies
- HTML-formatted email body with paragraph spacing and department signature
- Gmail Reply integration to send the generated response
- Automated-email notice with department contact details
- Customizable System Message
- Visual workflow automation using n8n

## Problem It Solves

Students and parents may contact the AIML Department with questions about:

- New admission enquiries
- AIML course and curriculum
- Eligibility and admission requirements
- Fee structure and scholarships
- Campus facilities and placements
- Department and faculty information
- General academic enquiries

Manually reading and responding to every email can create repetitive work. This workflow helps automate the initial response process and provide consistent communication. Enquiries requiring confirmed or detailed information should still be handled by the concerned department or admissions team.

## Workflow Process

1. A student or parent sends an email to the configured Gmail account.
2. The Gmail Trigger node detects the incoming email.
3. The email information is passed to the AI Agent.
4. The AI Agent processes the message using the configured System Message.
5. The Anthropic Chat Model generates a response based on the email and supplied instructions.
6. The AI Agent returns the generated email reply.
7. The Gmail Reply node sends the response to the original email conversation.
8. The response includes the department signature and configured automated-email contact notice.

### Workflow Architecture

```text
Incoming Email
      |
      v
Gmail Trigger
      |
      v
AI Agent <------ Anthropic Chat Model
      |
      v
Generated HTML Reply
      |
      v
Gmail Reply
      |
      v
Response Sent to Sender
```

**Note:** The Anthropic Chat Model is connected to the AI Agent as its language model. It is not a separate sequential email-processing node.

## AI Agent and Prompt Design

The AI Agent is configured with a System Message that defines:

- Its role as an email assistant representing the AIML Department of Aditya University, Surampalem
- The types of enquiries it should identify
- A professional, polite, and student-friendly communication tone
- Rules for using only verified department information
- Instructions not to invent admission dates, fees, eligibility criteria, scholarships, or placement statistics
- A consistent email structure with greeting, acknowledgement, relevant guidance, next step, and signature
- HTML output requirements for paragraph spacing and formatting

The generated reply is intended to follow this structure:

```html
<p>Dear Student,</p>

<p>Thank you for reaching out to the AIML Department
of Aditya University, Surampalem.</p>

<p>[Relevant response to the enquiry.]</p>

<p>[Next step or guidance, where applicable.]</p>

<p>Warm regards,<br>
Team AIML Department<br>
Aditya University<br>
Surampalem</p>

<p>This is an auto-generated email. For any further
queries, please contact 9492286588 or
aus.admissions@gmail.com.</p>
```

The exact output depends on the incoming email and configured prompt. The automated notice informs recipients that the response is automated and provides the department's contact channels. It cannot technically prevent recipients from replying to the email.

## Example Use Case

**Incoming email:**

```text
Subject: Enquiry about AIML admissions

Hello,

I am interested in joining the AIML programme at
Aditya University. Could you please guide me about
the admission process?

Thank you.
```

**Example generated response:**

```text
Dear Student,

Thank you for reaching out to the AIML Department
of Aditya University, Surampalem. We are happy to
know about your interest in our department.

We would be glad to guide you with your admission
enquiry. Please let us know the academic year you
are interested in and your current educational
qualification so that we can guide you regarding
the appropriate next steps.

For confirmed admission details, please contact
the university admissions team.

Warm regards,
Team AIML Department
Aditya University
Surampalem

This is an auto-generated email. For any further
queries, please contact 9492286588 or
aus.admissions@gmail.com.
```

This is an illustrative example. Actual replies are generated dynamically based on the received email and configured instructions.

## Tech Stack

- **n8n** – Visual workflow automation platform
- **Gmail Trigger** – Detects incoming email messages
- **AI Agent** – Coordinates the response-generation task
- **Anthropic Chat Model** – Large Language Model used to generate responses
- **Gmail Reply** – Sends the generated response in the email conversation
- **Prompt Engineering** – Defines response behaviour and formatting
- **HTML** – Structures the generated email body


## Screenshots


### Complete n8n Workflow

<img width="1217" height="576" alt="image" src="https://github.com/user-attachments/assets/e13abaa6-2a03-4fa2-9150-9259e3d4faca" />


### AI Agent Configuration

<img width="1881" height="831" alt="image-1" src="https://github.com/user-attachments/assets/120bfb6f-6f53-443a-a948-b1386699fd74" />


### Anthropic Chat Model Connection

<img width="1513" height="750" alt="image-2" src="https://github.com/user-attachments/assets/7b07fe80-888d-409d-a219-156e78914917" />

### Gmail Reply Configuration

<img width="1852" height="792" alt="image-3" src="https://github.com/user-attachments/assets/eae5ecb1-9241-400b-833d-ce9e193ad4da" />


### Example Generated Email

<img width="1596" height="746" alt="image-4" src="https://github.com/user-attachments/assets/f31af76a-433f-4519-9194-7e8cfd1baca1" />


## Folder Structure

```text
aiml-email-reply-agent-n8n/
|
|-- assets/
|   |-- complete-workflow.png
|   |-- ai-agent-configuration.png
|   |-- anthropic-chat-model.png
|   |-- gmail-reply-configuration.png
|   |-- generated-email-example.png
|
|-- workflow/
|   |-- email-reply-agent.json
|
|-- README.md
|-- .gitignore
```

Add the workflow JSON and screenshot files only if you have exported or captured them. Remove any placeholder image references for files you do not include.

## How to Use

1. Clone or download this repository.
2. Open your n8n instance.
3. Import the workflow JSON file if it is included in the repository. Otherwise, recreate the workflow using the architecture described above.
4. Configure your own Gmail credentials in the Gmail Trigger and Gmail Reply nodes.
5. Configure your Anthropic API credentials for the Chat Model.
6. Connect the Anthropic Chat Model to the AI Agent's Chat Model input.
7. Add the department-specific System Message to the AI Agent.
8. Map the incoming email fields and generated response to the appropriate Gmail Reply fields.
9. Test the workflow using a sample email.
10. Verify the generated response, recipient, reply thread, formatting, and contact notice.
11. Activate or publish the workflow after successful testing.

Node labels and configuration fields may vary depending on the n8n version.

## Current Implementation and Scope

The current workflow uses an LLM through the Anthropic Chat Model to generate email replies based on the incoming message and the System Message instructions.

**RAG is not implemented in the current workflow.** No document retriever or vector database is connected. The System Message provides behavioural instructions; it is not a RAG knowledge base.

The workflow should not be treated as an authoritative source for current admission dates, fee details, eligibility criteria, scholarships, or placement statistics unless verified department information is supplied through an approved source.

## Future Enhancements

- Integrate RAG with verified university and department documents
- Add human approval before sending sensitive or high-impact responses
- Add email classification and priority-based routing
- Add logging and monitoring for generated responses
- Add stronger input and output validation
- Evaluate response quality, relevance, and factual accuracy
- Add multilingual response support where required

## Security Note

- Never upload Gmail passwords, OAuth tokens, Anthropic API keys, or other credentials.
- Do not publish real student emails, personal information, or private conversations.
- Remove credential values from exported n8n workflow JSON before committing it.
- Use environment variables or n8n credentials for secrets.
- Use anonymized screenshots and sample emails in the public repository.
- Configure your own credentials when importing or recreating the workflow.

## Project Status

Developed as an AI-powered email automation project for the AIML Department of Aditya University, Surampalem.

The workflow should be tested with the intended Gmail account and current n8n configuration before being used for live communication.

## Author

**Amanitha Medanki**  
B.Tech – Artificial Intelligence and Machine Learning  
Aditya University, Surampalem

GitHub: https://github.com/amanithamedanki21
