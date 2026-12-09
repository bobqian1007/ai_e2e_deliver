# workspace-knowledge-maintenance Specification

## Purpose
Help readers locate domain policy, consumer capabilities, and engineering practices in the workspace knowledge base.

## Requirements

### Requirement: Classify knowledge by purpose

The skill SHALL place business goals and domain rules in Business, consumer-facing offerings, product goals, and user feedback in Product, and implementation, engineering standards, and technical goals in Technology.

#### Scenario: Headless phased platform

- **WHEN** a logistics capability is available through an API with features introduced in phases
- **THEN** Product documents the API's consumers, capabilities, and known phase status, and links to technical details in Technology

#### Scenario: Mixed insurance documentation

- **WHEN** a source discusses coverage rules, an application feature, and database design
- **THEN** Business owns the policy and coverage rules, Product owns the application feature, and Technology owns the database design

#### Scenario: Related goals across dimensions

- **WHEN** user reviews inform a responsiveness goal and the owning engineering team sets a system latency target
- **THEN** Product records the goal and cites the reviews, and Technology records the latency target with a link to the Product goal

### Requirement: Trace claims to authoritative sources

The skill SHALL treat owning subrepositories as the source of truth for their components, cite the maintained evidence, and allow related dimensions to quote or summarize a claim with attribution.

#### Scenario: Workspace summary conflicts with component source

- **WHEN** a workspace summary disagrees with the owning subrepository's maintained contract for the same release
- **THEN** the skill uses the contract as evidence, reports the discrepancy, and corrects the summary if improvement was requested

#### Scenario: Product feature implements a business rule

- **WHEN** a Product feature depends on a documented Business rule
- **THEN** Product may quote or summarize the rule and link to its source

### Requirement: Check or improve documentation within scope

The skill SHALL keep a check read-only and apply source-backed documentation edits when improvement is requested. It SHALL report unresolved gaps and verify affected links after edits.

#### Scenario: Evidence is incomplete

- **WHEN** a document describes a planned feature or its implementation lacks evidence of availability
- **THEN** the skill preserves the planned or unknown status and names the source needed to verify availability
