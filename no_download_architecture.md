# No-Download Architecture

## Core Principle

Avoid downloading full video files to the n8n VPS unless a downstream step truly requires file bytes and the infrastructure can safely handle the file size.

For 4K videos up to 8GB on a 2GB RAM VPS, full local download is risky because it can cause:

- disk exhaustion
- memory pressure
- timeout failures
- slow workflow execution
- incomplete processing
- duplicate retries
- accidental deletion before completion

## Safer Architecture Concept

Use Google Drive metadata first:

1. Trigger on new file or scheduled folder scan.
2. Read file metadata.
3. Validate file type and size.
4. Group related files into a batch.
5. Store file IDs, names, MIME types, sizes, and status.
6. Pass file IDs or Drive links to a downstream system if that system supports direct retrieval.
7. Mark files as ready for processing only after required metadata is complete.
8. Require manual approval or clear success confirmation before deletion.

## Metadata to Capture

Minimum metadata:

- file ID
- file name
- MIME type
- size in bytes
- folder ID
- created time
- modified time
- batch ID or grouping key
- processing status
- deletion eligibility

## When Download Might Be Required

Download may be required if:

- the downstream processor cannot access Google Drive directly
- the destination API requires multipart file upload
- thumbnail manipulation is needed locally
- the file must be transcoded, resized, or inspected with video tools

If download is required, it should be handled outside a low-resource VPS or with strict safeguards:

- use a worker with enough disk and memory
- stream where supported
- process one file at a time
- enforce file size limits
- add retry and cleanup rules
- never delete source files until verified success

## Credential Boundary

Google Drive credentials and OAuth tokens must stay under client control.

Adin/Codex should not accept:

- OAuth tokens
- API keys
- service account keys
- cookies
- passwords
- private Drive links containing sensitive data

Safe handoff materials:

- redacted screenshots
- fictional file metadata
- sample folder structure
- exported n8n workflow with credentials removed
- written description of expected file naming
- current-vs-expected processing examples

## Manual Approval Checkpoint

Before deleting files from Drive, the workflow should confirm:

- all required files were detected
- metadata validation passed
- downstream processing completed
- output was verified
- no duplicate batch is in progress
- deletion is allowed by client-defined policy

For early implementation, use manual approval before deletion.

## Safe First Implementation Shape

The safest first version should:

- detect metadata only
- create a processing summary
- mark what would be processed
- mark what would be deleted
- stop before deletion

Deletion should be enabled only after the client approves test results.
