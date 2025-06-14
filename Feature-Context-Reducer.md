# Migration Plan: Move Channel State to Context + Reducer

## Overview

This plan describes how to refactor channel-related state management from prop drilling to a context + reducer approach. The goal is to eliminate prop drilling, simplify component interfaces, and make state management more maintainable.

---

## 1. Current Prop Drilling

<details>
<summary>Diagram (Mermaid)</summary>

```mermaid
flowchart TD
  MainLayout["MainLayout"] -->|channels, handlers| ChannelDashboard["ChannelDashboard"]
  MainLayout -->|channels, onDeleteChannel| ChannelConfiguration["ChannelConfiguration"]
  ChannelDashboard -->|channels, searchText| ChannelGroup["ChannelGroup"]
  ChannelGroup -->|channels, searchText| ChannelList["ChannelList"]
  ChannelList -->|channel, handlers| ChannelCard["ChannelCard"]
  ChannelCard -->|onEdit, onCopy, onOpenStreamKey| StreamKeyDialog["StreamKeyDialog"]
  ChannelCard -->|onEdit| ChannelEditDialog["ChannelEditDialog"]
  Note1["Props are drilled from MainLayout down to ChannelCard and dialogs"]
  Note1 -.-> MainLayout
```
</details>

**Summary:**  
Props like `channels`, `onEdit`, `onCopy`, etc. are passed from `MainLayout` all the way down to `ChannelCard` and dialog components, resulting in significant prop drilling.

---

## 2. Proposed Context-Based State

<details>
<summary>Diagram (Mermaid)</summary>

```mermaid
flowchart TD
  MainLayout["MainLayout"] --> ChannelDashboard["ChannelDashboard"]
  MainLayout --> ChannelConfiguration["ChannelConfiguration"]
  ChannelDashboard --> ChannelGroup["ChannelGroup"]
  ChannelGroup --> ChannelList["ChannelList"]
  ChannelList --> ChannelCard["ChannelCard"]
  ChannelCard --> StreamKeyDialog["StreamKeyDialog"]
  ChannelCard --> ChannelEditDialog["ChannelEditDialog"]
  ChannelContext["ChannelContext (Provider)"] --- MainLayout
  ChannelCard --- ChannelContext
  ChannelList --- ChannelContext
  ChannelGroup --- ChannelContext
  ChannelDashboard --- ChannelContext
  ChannelConfiguration --- ChannelContext
  Note2["All channel state/actions accessed via context, no prop drilling"]
  Note2 -.-> ChannelContext
```
</details>

**Summary:**  
All channel state and actions are accessed via context, eliminating the need for prop drilling.

---

## 3. Migration Steps

### Preparation

- Review and document all channel-related state and actions (add, update, delete, etc.).
- Design the new context and reducer structure (`ChannelContext`).

### Implementation Steps

1. **Create/Expand ChannelContext**
   - Implement a context provider with a reducer to manage channel state and actions.
   - Move all channel state and handlers (add, update, delete, import, export) into the context.

2. **Refactor Top-Level Usage**
   - Update `MainLayout` to use the new context provider.
   - Remove channel-related props from `MainLayout`.

3. **Refactor Channel Management Components**
   - Update `ChannelDashboard` to consume channel state/actions from context.
   - Update `ChannelConfiguration` to consume channel state/actions from context.

4. **Refactor Nested Components**
   - Update `ChannelGroup` to use context for channel data.
   - Update `ChannelList` to use context for channel data and actions.
   - Update `ChannelCard` to use context for channel data and actions.
   - Update `StreamKeyDialog` and `ChannelEditDialog` to use context if needed.

5. **Clean Up**
   - Remove any now-unnecessary prop drilling.
   - Ensure all components use context for channel state/actions.

6. **Update Tests**
   - Update unit tests for all affected components to use the new context provider.
   - Mock context values as needed for isolated tests.

7. **Update Storybook**
   - Update all Storybook stories for affected components to use the new context provider.
   - Provide mock context values for stories.

---

## 4. Component Update Order

1. **ChannelContext** (create/expand)
2. **MainLayout** (wrap with provider, remove props)
3. **ChannelDashboard** (consume context)
4. **ChannelConfiguration** (consume context)
5. **ChannelGroup** (consume context)
6. **ChannelList** (consume context)
7. **ChannelCard** (consume context)
8. **StreamKeyDialog** / **ChannelEditDialog** (if needed)
9. **Tests** (update for all above)
10. **Storybook** (update for all above)

---

## 5. Notes

- The goal is to eliminate prop drilling for channel state/actions by using a context + reducer.
- All channel-related state and actions should be accessed via context.
- All affected components, tests, and stories must be updated to use the new context.
- See diagrams above for before/after state.

--- 