# Video Processing Test Plan

## Test Goal

Confirm that a Google Drive video workflow can detect, validate, group, and prepare uploaded files without downloading large videos or deleting files prematurely.

## Test Environment

Use a test Google Drive folder controlled by the client.

Use disposable files only:

- small dummy video file
- sample thumbnail image
- sample hashtags text file
- sample tags text file

Do not use real client videos or private content during early tests.

## Test Cases

### 1. Complete Batch Detected

Input:
- one video file
- one thumbnail file
- one tags file
- one hashtags file

Expected result:
- workflow captures metadata for all files
- batch status becomes `ready_for_processing`
- no file is downloaded unless explicitly required
- no file is deleted

### 2. Missing Thumbnail

Input:
- video file
- tags file
- hashtags file

Expected result:
- batch status becomes `waiting_for_required_file`
- missing thumbnail is listed
- no deletion is allowed

### 3. Oversized Video

Input:
- video metadata showing size above allowed threshold

Expected result:
- workflow marks file as `requires_special_handling`
- local download is blocked
- client review is required

### 4. Unsupported MIME Type

Input:
- file with unexpected MIME type

Expected result:
- workflow marks file as `invalid_type`
- file is not processed
- deletion is not allowed

### 5. Duplicate Upload

Input:
- same file name or same file ID appears twice

Expected result:
- workflow detects duplicate by file ID first
- file name duplicate is flagged for manual review
- only one processing record is active

### 6. Partial Processing Failure

Input:
- downstream processing returns an error

Expected result:
- batch status becomes `processing_failed`
- error is logged
- source files remain in Google Drive
- retry decision is manual or policy-based

### 7. Deletion Approval

Input:
- processing status is successful

Expected result:
- workflow marks files as `eligible_for_deletion`
- manual approval is required before deletion in early versions
- deletion action logs file IDs and timestamps

## Output Checks

For each test, verify:

- file IDs are recorded
- file names are correct
- MIME types are correct
- file sizes are recorded
- batch grouping is correct
- status is understandable
- errors are visible
- no accidental deletion occurs

## Acceptance Criteria

The workflow is ready for implementation only when:

- batch grouping rules are clear
- file validation rules are clear
- no-download strategy is confirmed
- deletion criteria are written and approved
- test data is available
- credential handling stays under client control
- client approves whether deletion can ever be automatic
