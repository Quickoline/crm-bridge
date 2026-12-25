# CRM Antigravity Bridge (`agy` CLI / OAuth / ACP)

Drop-in Node.js/TypeScript backend and React frontend module for running **non-API-based (subscription/CLI) Google Antigravity** inside your CRM Code Studio.

## What's Included

- **`src/server/cliInstaller.ts`**: Finds `agy` on `PATH` or downloads & SHA-512 verifies Google's official Antigravity CLI runtime into your CRM state directory.
- **`src/server/profileManager.ts`**: Isolates each CRM user/workspace in its own `GEMINI_HOME` profile, strips ambient API keys, and configures file-based token storage (`AGY_ACP_FORCE_FILE_STORAGE=1`).
- **`src/server/authService.ts`**: Implements `agy acp --login` headless OAuth code/URL sign-in, loopback callback validation/forwarding, sign-out, and per-model `thought_level` catalog discovery.
- **`src/server/acpClient.ts` & `src/server/studioManager.ts`**: NDJSON JSON-RPC 2.0 ACP client handling `initialize` → `authenticate` → `session/new` → `session/prompt`, diff-only editing (`writeTextFile: false`), workspace-scoped `fs/read_text_file`, permission enforcement, `interaction_*` / `ask_question` prompts, and CRM HTTP MCP injection.
- **`src/server/expressRouter.ts`**: Express router (`/api/antigravity/*`) + WebSocket broadcaster (`/ws/antigravity`).
- **`src/client/useAntigravityStudio.ts` & `src/client/AntigravityComponents.tsx`**: React hook and drop-in Code Studio component.

## Quick Backend Integration (Express)

```ts
import http from "node:http";
import express from "express";
import {
  AntigravityStudioManager,
  attachAntigravityWebSocket,
  createAntigravityRouter,
} from "./crm-antigravity-bridge/src/index.js";

const app = express();
const server = http.createServer(app);

const antigravity = new AntigravityStudioManager({
  stateDir: "./.crm-antigravity-state",
  authMethod: "oauth-personal",
  // Optional: expose your CRM's authenticated HTTP MCP server to Antigravity
  mcpServers: [
    {
      type: "http",
      name: "crm-tools",
      url: "http://127.0.0.1:4000/mcp",
    },
  ],
  crmSystemPromptAppend: "You are working inside the CRM Code Studio.",
});

app.use("/api/antigravity", createAntigravityRouter(antigravity));
attachAntigravityWebSocket(server, antigravity, "/ws/antigravity");

server.listen(4000);
```

## Quick Frontend Integration (React)

```tsx
import { AntigravityStudioPanel } from "./crm-antigravity-bridge/src/client/AntigravityComponents";

export function CrmCodeStudio({ leadId, workspaceRoot }: { leadId: string; workspaceRoot: string }) {
  return (
    <AntigravityStudioPanel
      apiBaseUrl="/api/antigravity"
      wsUrl={`ws://${window.location.host}/ws/antigravity`}
      threadId={`crm-lead-${leadId}`}
      workspaceRoot={workspaceRoot}
      crmContext={[{ kind: "lead", id: leadId, title: `Lead #${leadId}` }]}
    />
  );
}
```

# crm-bridge
