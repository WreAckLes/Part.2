# Part.2 — Architecture

## Current verified shape
The repository is a static front-end academic website prototype. The exact technology and page structure should be confirmed against the current source files before major changes.

## Known structural issue
The files contact us.html, gallery.html and inquiry.html have identical source content in the audited baseline. Their intended roles are therefore not represented by distinct page implementations at present.

## Current architecture boundaries
A production backend, persistent data store or working enquiry-processing service is not established in the documented baseline. Visible forms and links must be tested before being described as functional.

## Proposed structure
- Shared navigation and consistent page shell.
- A distinct page for each confirmed user need.
- Shared styles and reusable components where the current stack supports them.
- Clearly defined form behaviour and validation.

## Decisions to confirm
- Original project subject and audience.
- Whether the three duplicated pages should be separated or consolidated.
- Current build tools and dependencies.
- Whether any backend functionality is required by the brief.

## Status
This file records the current known structural issue and design questions. It is not a claim that a new architecture has been implemented.
