# Repository Alignment

## Purpose

This document explains how `parasol-insurance-lab` fits into the current Application Platform transition.

## Current role

This repository is the temporary implementation reference for the standalone MVP.

It is used to:

- validate the first standalone cluster path
- exercise the application delivery model progressively
- keep implementation feedback close to the evolving platform model

## Target role

Over time, responsibilities should converge toward:

- `etx_app_platform_index` for strategy, architecture, and contracts
- `etx_app_platform_bootstrap` for bootstrap ownership
- `etx_app_platform_services` for grouped shared services
- `etx_app_base_app` for the canonical application repository pattern

## Transition rule

Until the migration is complete, this repository remains valid as the execution reference for the standalone MVP.
