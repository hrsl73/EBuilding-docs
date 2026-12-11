# Xobito vs E-Connect — Migration & Gap Analysis Documentation

> **Sources**: Live exploration of `https://app.xobito.com/e-building` + codebase audit of `e-connect-frontend`, `e-connect-admin`, `e-connect-backend`, `e-connect-ai-services`, and `e-connect-mobile`.

---

## 1. Implemented Modules — Feature Gaps & E-Connect Additions

| Module Area | E-Connect Route | Missing in E-Connect (vs Xobito) | Additional in E-Connect (Not in Xobito) |
| :--- | :--- | :--- | :--- |
| **Chat → Inbox** | `/inbox` | Template sending in composer (`INVALID_MODE`), media/file attachments, emoji & reactions, quoted replies, flagged messages, `Pinned` / `Waiting for customer` views, date-range & `Longest waiting` sort, Export chats, bulk select, `Start a new chat`, `Search in chat`, `@mention` in internal notes, `Department` field, `Broadcast` / `Star` / `Schedule` / `Custom objects` tabs. | **Call Logging** (`LogCallModal` inbound/outbound + stage update), dedicated **Call Logs tab** & Call filter in Activity timeline, **Lead-centric filter tabs** (`due_today`, `overdue`) and **Source** filter. |
| **Tasks** | `/tasks` | `Linked to` Contact/Chat badge + Copy Phone, `Priority` levels + agent presence (`Offline`/`Away`), `Reminder` heads-up, `Column settings`, `Export`, `Select all` bulk actions. | **Calendar View** (`TaskCalendar` alongside `TaskTable`) and dedicated **Reschedule Task** modal (`RescheduleTaskDialog`). |
| **Chatbot** | `/automation/chatbot`<br>`/automation/chatbot/:id` | `Chatbot library`, `Create with AI`, `Versions` & `Conversations` tabs; 16+ node types (`Video`, `Audio`, `Canned`, `Carousel`, `Product`, `Catalog`, `Product List`, `Product Carousel`, `WA Flow`, `Jump`, `API Call`, `Contact`, `Other Bot`, `Webhook`); `Mini Map`, `Export`. | **`first_message` & `stage_changed` triggers** (Xobito uses keyword triggers), **`set_custom_field`** action, built-in **Live Test Chat** panel, and **Drop-off Analytics** panel inside the builder. |
| **Templates** | `/automation/templates` | `Create` / `Publish` template, `Create with AI`, `Template library`, `Template tags`, Table/Grid toggle, `Export`, `Template Settings` (broadcast category-change behavior). | JSON component preview dialog directly on synced templates. |
| **Channels** | `/admin/channels` | Provider tabs (`Instagram`, `Facebook`), Status tabs, Portfolio Messaging Limit & Quality Rating cards, `Sent Today` & `Service messages this month` progress bars, 8-tab Channel Detail view (`Overview`, `Profile`, `Identity`, `Security`, `Usage & cost`, `Developer`, `Setup`, `Meta`). | Inline channel switcher in sidebar (`OrganizationSwitcherMenu`) with per-channel unread counts. |
| **Settings (Core 4)** | `/admin/settings` | `Contacts` module custom fields; 9 extra field types (`Long text`, `Currency`, `Date and time`, `Multi-select`, `Checkbox`, `URL`, `Email`, `Phone`, `File upload`); drag-and-drop stage reordering. | **Stage Reasons** grouped by outcome (`open`, `won`, `on_hold`, `lost`) and **Opted-out Leads list** with one-click opt-back-in action. |

---

## 2. Additional Pages & Capabilities Built in E-Connect (Not in Xobito)

- **My Day (`/my-day`)**: Dedicated daily productivity workspace with greeting & summary metrics (`PlanSummaryCard`), prioritized "Next task" card with skip cycle (`NextTaskCard`), grouped task list (`do now`, `overdue`, `new leads`, `replies`, `meetings`, `later today`, `done`), notifications feed, upcoming schedule, and "Move unfinished tasks".
- **Tasks Calendar View (`/tasks`)**: Dual List + Calendar view (`TaskCalendar`) + `RescheduleTaskDialog` (Xobito only has Table view).
- **Call Logging (`/inbox`)**: `LogCallModal` + Call Logs tab + Call timeline filter.
- **Chatbot Live Test & Drop-off Analytics (`/automation/chatbot/:id`)**: Integrated live Test Chat simulator and Drop-off analytics panel inside the visual flow builder, plus `first_message` and `stage_changed` triggers.
- **Stage Reasons & Opt-back-in (`/admin/settings`)**: Outcome-mapped stage reasons (`open`, `won`, `on_hold`, `lost`) and opted-out leads recovery list.
- **Planned Placeholder Routes**: `Auto Assignment` (`/automation/assign`), `One Page Report` (`/insights/report`), `Import Leads` (`/admin/import`), plus `e-connect-mobile` (Flutter hybrid app) and `e-connect-ai-services` (FastAPI scaffold).

---

## 3. Unimplemented Xobito Modules (30 Screenshots)

1. **Dashboard** (`https://app.xobito.com/e-building/dashboard`) — *Placeholder `/insights/dashboard`*
   ![Dashboard](./screenshots/01_dashboard.png)
2. **Chat → History** (`https://app.xobito.com/e-building/chat/history`)
   ![Chat History](./screenshots/02_chat_history.png)
3. **Chat → Stages** (`https://app.xobito.com/e-building/chat/stage`) — *Placeholder `/stages`*
   ![Chat Stages](./screenshots/03_chat_stages.png)
4. **CRM → Contacts** (`https://app.xobito.com/e-building/crm/contact`)
   ![CRM Contacts](./screenshots/04_crm_contacts.png)
5. **CRM → Pipeline** (`https://app.xobito.com/e-building/crm/pipeline`)
   ![CRM Pipeline](./screenshots/05_crm_pipeline.png)
6. **Segments** (`https://app.xobito.com/e-building/segment`)
   ![Segments](./screenshots/06_segments.png)
7. **Broadcasts** (`https://app.xobito.com/e-building/broadcast`)
   ![Broadcasts](./screenshots/07_broadcasts.png)
8. **Auto Responder** (`https://app.xobito.com/e-building/auto-responder`)
   ![Auto Responder](./screenshots/08_auto_responder.png)
9. **AI Agent** (`https://app.xobito.com/e-building/ai-agent`)
   ![AI Agent](./screenshots/09_ai_agent.png)
10. **Workflow** (`https://app.xobito.com/e-building/workflow`)
    ![Workflow](./screenshots/10_workflow.png)
11. **Flows** (`https://app.xobito.com/e-building/flow`)
    ![Flows](./screenshots/11_flows.png)
12. **Commerce → Catalog Accounts** (`https://app.xobito.com/e-building/catalog/account`)
    ![Catalog Accounts](./screenshots/12_commerce_catalog_accounts.png)
13. **Commerce → Catalog** (`https://app.xobito.com/e-building/catalog`)
    ![Catalog](./screenshots/13_commerce_catalog.png)
14. **Commerce → Products** (`https://app.xobito.com/e-building/catalog/product`)
    ![Products](./screenshots/14_commerce_products.png)
15. **Integrations** (`https://app.xobito.com/e-building/integration`)
    ![Integrations](./screenshots/15_integrations.png)
16. **Tools** (`https://app.xobito.com/e-building/tools`)
    ![Tools](./screenshots/16_tools.png)
17. **Developers → API Keys** (`https://app.xobito.com/e-building/developer/api-keys`)
    ![API Keys](./screenshots/17_dev_api_keys.png)
18. **Developers → Webhooks** (`https://app.xobito.com/e-building/developer/webhook`)
    ![Webhooks](./screenshots/18_dev_webhooks.png)
19. **Developers → MCP** (`https://app.xobito.com/e-building/developer/mcp`)
    ![MCP](./screenshots/19_dev_mcp.png)
20. **Settings → Custom Object** (`https://app.xobito.com/e-building/setting/general/custom-object/contact`)
    ![Custom Object](./screenshots/20_setting_custom_object.png)
21. **Settings → Canned Response** (`https://app.xobito.com/e-building/setting/general/canned-response`)
    ![Canned Response](./screenshots/21_setting_canned_response.png)
22. **Settings → CRM Tag** (`https://app.xobito.com/e-building/setting/crm/tag`)
    ![CRM Tag](./screenshots/22_setting_crm_tag.png)
23. **Settings → CRM Pipeline Stage** (`https://app.xobito.com/e-building/setting/crm/pipeline`)
    ![CRM Pipeline Stage](./screenshots/23_setting_crm_pipeline.png)
24. **Settings → Template Tag** (`https://app.xobito.com/e-building/setting/template/tag`)
    ![Template Tag](./screenshots/24_setting_template_tag.png)
25. **Settings → Template Settings** (`https://app.xobito.com/e-building/setting/general/template`)
    ![Template Settings](./screenshots/25_setting_template_setting.png)
26. **Settings → Chat Auto-Close** (`https://app.xobito.com/e-building/setting/chat/auto-close`)
    ![Chat Auto-Close](./screenshots/26_setting_chat_auto_close.png)
27. **Organization → Details** (`https://app.xobito.com/e-building/organization/details`) — *Placeholder `/admin/organization`*
    ![Org Details](./screenshots/27_org_details.png)
28. **Organization → Users** (`https://app.xobito.com/e-building/organization/user`) — *Placeholder `/admin/team`*
    ![Org Users](./screenshots/28_org_users.png)
29. **Organization → Departments** (`https://app.xobito.com/e-building/organization/department`)
    ![Org Departments](./screenshots/29_org_departments.png)
30. **Organization → Roles** (`https://app.xobito.com/e-building/organization/role`)
    ![Org Roles](./screenshots/30_org_roles.png)
