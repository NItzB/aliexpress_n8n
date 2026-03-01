# Human-in-the-Loop (HITL) Workflow Flowchart

Below is the architecture for the 3-part workflow system that allows you to manually review and approve AI-generated WhatsApp posts before they are sent to the main group.

```mermaid
graph TD
    %% Define Styles
    classDef sheet fill:#0f9d58,stroke:#fff,stroke-width:2px,color:#fff;
    classDef n8n fill:#ff6600,stroke:#fff,stroke-width:2px,color:#fff;
    classDef waTest fill:#25d366,stroke:#fff,stroke-width:2px,color:#fff;
    classDef waMain fill:#128c7e,stroke:#fff,stroke-width:2px,color:#fff;
    classDef human fill:#4285f4,stroke:#fff,stroke-width:2px,color:#fff;

    %% Data Source
    DB[(Google Sheet)]:::sheet

    %% WORKFLOW 1: The Generator
    subgraph "Workflow 1: Generator (Runs every X mins)"
        W1_Trigger((Schedule)):::n8n --> W1_Read[Read Empty Status Rows]:::n8n
        W1_Read --> W1_AI[Generate AI Post & Short Link]:::n8n
        W1_AI --> W1_SendTest[Send to TEST Group with ID Hash]:::n8n
        W1_SendTest --> W1_UpdateSheet[Update Status: 'Pending']:::n8n
    end

    %% WORKFLOW 2: The Listener
    subgraph "Workflow 2: Listener (Runs Instantly on Reply)"
        W2_Webhook((WhatsApp Webhook)):::n8n --> W2_Filter{Is Reply to Bot?}:::n8n
        W2_Filter -- Yes --> W2_CheckText{Text = 'Approve' or 'Reject'?}:::n8n
        
        W2_CheckText -- "'Approve'" --> W2_Regex[Extract ID Hash from Original MSG]:::n8n
        W2_Regex --> W2_Approve[Update Sheet Status: 'Approved']:::n8n
        
        W2_CheckText -- "'Reject [Reason]'" --> W2_Regex2[Extract ID Hash]:::n8n
        W2_Regex2 --> W2_Reject[Update Sheet Status: 'Rejected' & Save Reason to 'Feedback' Column]:::n8n
    end

    %% WORKFLOW 3: The Publisher
    subgraph "Workflow 3: Publisher (Runs on Schedule)"
        W3_Trigger((Schedule)):::n8n --> W3_Read[Read 'Approved' Rows]:::n8n
        W3_Read --> W3_SendMain[Send strictly to MAIN Group]:::n8n
        W3_SendMain --> W3_UpdateSheet[Update Status: 'Published']:::n8n
    end

    %% Human Action
    HumanAction((YOU - Reviewer)):::human

    %% Connections
    DB -.-> W1_Read
    W1_UpdateSheet -.-> DB
    W1_SendTest ==>|Message| TestGroup((Test WA Group)):::waTest
    
    TestGroup -.-> HumanAction
    HumanAction ==>|Reply 'Approve'| W2_Webhook
    W2_Approve -.-> DB
    W2_Reject -.-> DB
    
    DB -.-> W3_Read
    W3_UpdateSheet -.-> DB
    W3_SendMain ==>|Final Post| MainGroup((Main WA Group)):::waMain
```

### How it Works in Practice:

1. **Workflow 1** wakes up, finds an empty row, creates the pitch, and sends it to your **WhatsApp Test Group**. It includes a tiny invisible code at the end (e.g., `#R12` for Row 12). The sheet is marked `Pending`.
2. You look at your WhatsApp on your phone. If the text and image look great, you hit **Reply** on that message and type **"Approve"**.
3. **Workflow 2** instantly catches your reply via Webhook, looks at the invisible `#R12` code on the message you replied to, connects the dots, and immediately changes Row 12 in the Google Sheet to `Approved`. *(If you reply "Reject", it marks it `Rejected` so you can manually fix it later).*
4. **Workflow 3** wakes up on its own schedule (e.g., every 3 hours), finds any row marked `Approved`, blasts it cleanly to the massive **Main WhatsApp Group**, and marks the sheet `Published`.
