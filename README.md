
# AutoHotkey Project Command Centre

### Desktop Productivity & Project Management Automation | AutoHotkey · n8n · Notion API · Slack

A desktop-based project management command centre built with AutoHotkey, n8n, and the Notion API.

The system provides an interactive desktop dashboard for managing tasks, ideas, reminders, notes, and decisions through automated Create, List, Update, and Delete operations.

Instead of navigating through Notion manually, users can initiate project-management actions from a desktop interface. AutoHotkey captures the requested operation, n8n processes and validates the input, and HTTP requests interact with Notion's block and page APIs. Slack provides execution summaries and operation feedback.

---

## 📚 Project Documentation

The complete project documentation explains the desktop interface, automation architecture, Notion API integration, CRUD operations, and practical execution evidence.

**[View Complete AutoHotkey Project Command Centre Documentation (PDF)](./pdf_documentation/autohotkey_project_command_centre_documentation.pdf)**

The document includes the command dashboard, overall workflow architecture, Create, List, Update and Delete operations, and corresponding Slack execution outputs.

---

## 🎯 Project Overview

The AutoHotkey Project Command Centre was developed to provide a centralised desktop interface for managing project-related information stored in Notion.

The desktop dashboard exposes dedicated actions for:

- Create
- List
- Update
- Delete
- Plan Tomorrow
- Review Today
- Close Today
- Cancel

Each main operation can contain additional options and selections to define exactly what the user wants to perform.

The system supports five types of project records:

- Task
- Idea
- Reminder
- Note
- Decision

The requested action and its associated information are passed from AutoHotkey to n8n through a webhook.

n8n validates the incoming data and communicates with Notion through HTTP requests. After the operation is processed, a structured execution summary is prepared and delivered through Slack.

The result is a desktop-driven productivity system that connects a custom command interface with Notion's block-based content architecture.

---

## ✨ Key Capabilities

### 🖥️ Desktop Command Centre

- Custom AutoHotkey desktop interface.
- Dedicated controls for Create, List, Update, and Delete.
- Direct access to Plan Tomorrow, Review Today, and Close Today.
- Context-specific options within each main operation.
- Centralised interface for initiating Notion project-management actions.

### ➕ Create Operations

Creates new Notion records using structured user input.

Supported record types:

- Tasks
- Ideas
- Reminders
- Notes
- Decisions

The user provides the record type, title, details, and priority before submitting the operation.

### 📋 List & Retrieval Operations

Provides different ways to retrieve existing project records.

**Available scopes:**

| Scope | Purpose |
|---|---|
| Today | Retrieves today's records |
| Tomorrow | Retrieves records planned for tomorrow |
| Pending | Retrieves pending records |
| Completed | Retrieves completed records |
| All | Retrieves records across all available scopes |

Users can also filter the results by record type:

- All
- Task
- Note
- Idea
- Decision
- Reminder

### ✏️ Update Operations

Supports updating both existing records and creating new records through the update interface.

The dashboard allows users to specify:

- Whether the operation concerns an existing or new item.
- The record type.
- The field to update.
- The applicable record scope.
- The previous value, when known and relevant.
- The new value to be applied.

The available scopes include Today, Tomorrow, Pending, Completed, and All.

The optional previous-value input provides additional information when identifying or matching an existing value.

### 🗑️ Delete Operations

Supports two deletion modes:

- Delete a single selected block.
- Delete an entire selected list of blocks.

The user can select the relevant scope, including Today, Tomorrow, Pending, Completed, or All.

Before submitting a deletion, the interface requires the user to select a confirmation checkbox acknowledging that the selected item will be deleted.

This introduces an explicit confirmation step before the destructive operation is executed.

---

## 🏗️ System Architecture

The system uses a desktop-to-workflow architecture connecting AutoHotkey, n8n, Notion, and Slack.

### 1. AutoHotkey Desktop Interface

AutoHotkey provides the interactive desktop command dashboard.

The user selects an operation and supplies the required parameters through the corresponding interface.

The prepared request is sent to an n8n webhook, allowing the desktop application to initiate the automation without requiring the user to interact directly with the underlying workflow.

### 2. Webhook-Based Request Processing

The n8n webhook receives the input submitted by the AutoHotkey interface.

The incoming data is processed through Code nodes and conditional validation.

The validation stage checks whether the required information is available before the requested operation proceeds.

### 3. Notion API Integration

The project uses HTTP requests to interact with Notion's API for block-level operations.

Rather than relying on a native n8n integration for every block operation, the workflow uses HTTP requests to communicate with Notion and perform the required operations.

This allows the system to manage Notion content through dedicated API requests.

### 4. Operation-Based Workflow Routing

The submitted operation is routed through the appropriate processing path.

| Operation | Workflow Responsibility |
|---|---|
| Create | Prepares and creates a new Notion record |
| List | Retrieves records using the selected scope and filters |
| Update | Identifies the target and applies the requested field changes |
| Delete | Processes single-block or list-level deletion requests |

Each operation has its own required input structure and processing logic.

### 5. Slack Execution Feedback

After the requested operation is processed, the workflow prepares a structured response and sends it through Slack.

The Slack output provides feedback on operations such as record creation, reminders, listing, updating, and deletion.

This provides a visible execution summary without requiring users to inspect the n8n execution interface.

---

## 🔄 End-to-End Processing Flow

The overall processing sequence is:

1. User opens the AutoHotkey Project Command Centre.
2. User selects an operation from the desktop dashboard.
3. Required fields and options are submitted.
4. AutoHotkey sends the request to the n8n webhook.
5. n8n validates and prepares the incoming data.
6. The request is routed through the corresponding CRUD workflow.
7. HTTP requests interact with the Notion API.
8. The operation is processed against the relevant Notion content.
9. The resulting execution information is prepared.
10. A structured operation summary is delivered through Slack.

---

## 🧩 Notion Record Types & Operations

The system supports five content types across its project-management operations.

| Record Type | Intended Use |
|---|---|
| Task | Work items and activities requiring completion |
| Idea | Ideas and concepts to retain |
| Reminder | Items requiring future attention |
| Note | General information and reference material |
| Decision | Recorded decisions and related information |

The available Create, List, Update, and Delete operations provide a common interface for managing these different record types.

---

## 🛠️ Technical Stack

| Technology | Purpose |
|---|---|
| AutoHotkey | Desktop command interface and user input |
| n8n | Workflow automation and orchestration |
| Notion API | Block and page-level content operations |
| HTTP Request | API communication with Notion |
| Webhooks | Receives desktop application requests |
| Code Nodes | Input processing and data preparation |
| IF / Switch Nodes | Validation and conditional workflow routing |
| Slack | Execution summaries and operation feedback |

---

## 🖼️ Architecture & Implementation Evidence

The project documentation contains practical evidence of the desktop interface, workflow architecture, and operation outputs.

Included evidence covers:

- AutoHotkey Project Command Centre dashboard.
- Create Task Slack output.
- Create Reminder Slack output.
- List Reminder output.
- Update Existing Block output.
- Update New Block output.
- Delete Task output.
- Overall n8n workflow architecture for Create, List, Update, and Delete.

**[Explore the Complete Architecture & Implementation Documentation](./pdf_documentation/autohotkey_project_command_centre_documentation.pdf)**

---

## 🎥 Demonstration Videos & Implementation Access

Three demonstration videos have been recorded for this project.

The recordings explain the desktop command interface, workflow architecture, Notion API integration, and practical execution of the different project-management operations.

They provide a walkthrough of how the system works beyond the screenshots and written documentation.

### Why the Demonstration Videos Are Not Publicly Uploaded

The recorded demonstrations contain implementation-specific information and environment-related details.

To avoid exposing sensitive configuration, connected-account information, and internal implementation details, the three demonstration videos are being retained privately rather than uploaded to a public video platform.

The recordings are available for a controlled technical walkthrough when required for project evaluation or an authorised technical review.

### Complete n8n Workflow Implementation

The complete n8n workflow JSON exports have also been retained separately.

They are not uploaded to this public repository or hosted in a separate private GitHub repository. This is a deliberate decision to protect the complete workflow implementation and environment-specific configuration from unrestricted distribution.

The workflow exports can be made available for an authorised technical review after sensitive credentials, identifiers, and environment-specific values have been removed or safely substituted.

This public repository focuses on the project architecture, technical documentation, and implementation evidence without exposing the complete underlying workflow assets.

---

## ⚙️ Engineering Focus

This project demonstrates practical experience in building a desktop-driven automation system involving:

- Custom desktop interface development.
- AutoHotkey-to-webhook communication.
- Workflow orchestration through n8n.
- REST API integration with Notion.
- Block-level content operations.
- Structured input handling and validation.
- Conditional workflow routing.
- Multi-option CRUD interfaces.
- Record scope and type filtering.
- Explicit confirmation for destructive operations.
- Automated Slack execution feedback.

The implementation connects a desktop user interface with a cloud-based workflow engine and an external productivity platform, creating a unified command interface for structured project management.

---

## 🏁 Project Outcome

The AutoHotkey Project Command Centre demonstrates how a custom desktop interface can be connected to workflow automation and external APIs to provide a more direct way of managing productivity data.

By combining AutoHotkey, n8n, Notion API requests, and Slack notifications, the system turns a desktop dashboard into an operational interface for creating, retrieving, updating, and deleting structured project records.

The result is a desktop-based project management command centre that connects local user interaction with automated cloud operations.
