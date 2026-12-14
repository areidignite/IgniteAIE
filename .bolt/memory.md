# Project memory

## Product intent & audience

- App integrates with AWS and Google Drive; includes a knowledge base with search and file upload, backed by Supabase edge functions.
- Uses an AI model list loaded via AWS (likely Bedrock); a visible error occurs when AWS credentials fail.
- Audience inferred to be the owner/admin; single-user or small-team usage with a personal Google sign-in connection.

## Brand personality & voice

- Practical, step-by-step, action-oriented guidance with UI-specific navigation cues.

## Visual design & UX direction

- Built on the vite-react + Tailwind + Lucide React template; UI expected to be polished and production-quality rather than template-default (per `.bolt/prompt`).
- App UI includes a database icon in the top menu leading to a Secrets management screen.

## Decisions, constraints & rationale

- Backend secrets (AWS credentials, etc.) live in Supabase edge function secrets, never in chat or code.
- Prior incident: multiple API keys (two AWS access keys, one Google Cloud service account key) were exposed in chat. Remediation: rotate AWS keys, delete the Google service account key (Drive uses OAuth, so no replacement needed).
- Rotation in progress: a new AWS access key is being created (use case: "Application running outside AWS"); new values go directly into `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` secrets.
- Only one AWS key should be active at a time; after the new key is confirmed working (model list loads, knowledge base search passes), the two old leaked keys should be deleted.
- Ongoing constraint: never paste credentials into chat; no key values stored in memory.

## Open questions & assumptions

- Exact AWS services in use (S3 assumed for storage; Bedrock assumed for AI models) and which IAM users own the leaked keys are unknown.
- Whether anything external still depends on the Google service account key is unconfirmed; assumed safe to delete.
- It's unknown whether the user completed the rotation and secret updates; verification steps suggested: reload app, confirm model list loads, run a knowledge base search, then delete old keys.