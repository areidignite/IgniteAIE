# Project memory

## Product intent & audience

- App integrates with AWS (S3 and/or related services) and Google Drive; includes a knowledge base with search and file upload functionality backed by Supabase edge functions.
- Audience inferred to be the owner/admin of the app; single-user or small-team usage with a personal Google sign-in connection.

## Brand personality & voice

- Assistant guidance is practical and step-by-step; project tone favors clear, action-oriented instructions.

## Visual design & UX direction

- Built on the vite-react + Tailwind + Lucide React template; custom UI is expected to be polished and production-quality rather than template-default (per `.bolt/prompt`).
- No specific design system, palette, or component choices observed yet.

## Decisions, constraints & rationale

- Backend secrets (e.g., AWS credentials) are stored in Supabase edge function secrets, not in chat or code.
- Security incident (this turn): 3 API keys were exposed in chat — two AWS access keys (ending 45XO and TROR) and a Google Cloud service account key. Remediation plan: rotate AWS keys (create new → update secrets → deactivate → delete), delete the Google service account key (no replacement needed; Drive uses OAuth sign-in, not a service account key).
- Ongoing constraint: never paste credentials into chat; use secure storage (Supabase secrets) only. Do not record any key values in memory.
- Only one AWS key is active in the app at a time; the second leaked key was redundant and should be deleted without replacement.

## Open questions & assumptions

- Exact AWS services used (S3 assumed) and which IAM users own the leaked keys are unknown.
- Whether anything external still depends on the Google service account key is unconfirmed; assumed it can be safely deleted.
- It's unknown whether the user completed the rotation and secret updates; verification steps (knowledge base search + file upload test) were suggested.