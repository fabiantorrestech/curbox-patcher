# 1. Record architecture decisions

Date: 2026-11-29

## Status

Accepted

## Context

The patches in this repository change Curbox in ways that are costly to undo once people run them, such as where data is stored. The reasons behind those choices were only kept in session notes that are not committed, so a later reader could not tell why a patch is shaped the way it is.

## Decision

We will keep Architecture Decision Records in `doc/adr/`, as described by Michael Nygard in "Documenting Architecture Decisions" (2011). Each record covers one decision, is numbered, and is never rewritten once accepted; a changed decision gets a new record that supersedes the old one.

## Consequences

The reasons for costly choices are kept next to the patches and survive past any one session. Writing a record adds a small step to each such change, and records can fall behind if that step is skipped.
