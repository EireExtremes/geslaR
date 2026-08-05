# Repository Overview: geslaR

## Purpose

This repository is the source for a software package that provides
convenient access to a large, global dataset of high-frequency
sea-level measurements used by researchers who study tides, storm
surges, and extreme sea levels. The underlying dataset is
distributed as a very large collection of files (tens of gigabytes),
which in its original form is impractical for most researchers to
download and work with in full. This repository's contribution is a
tool that removes that practical barrier: it lets a researcher pull
only the specific records they need (by country, year, or site)
directly into their analysis environment, without ever having to
download or store the full archive. The work sits within a broader
research effort, funded by Science Foundation Ireland, that studies
extreme sea-level events; this package is the data-access
infrastructure that supports that wider research, rather than the
statistical analysis itself.

## What was done

- Designed and built a small package offering three complementary
  ways to obtain the dataset: downloading it in full to a local
  machine, querying only a chosen subset (by country, year, or site)
  directly from remote storage without downloading anything else,
  and browsing/filtering the data interactively through a built-in
  web application.
- Converted the dataset from its original row-based text format into
  a more compact, column-oriented file format, and hosted the
  converted files in cloud object storage so they could be queried
  remotely and efficiently, including from within the package's
  functions.
- Added supporting functions so that a subset of data fetched by the
  package could be saved to a file and later read back in, letting
  users store and re-use query results without repeating a query.
- Built an automated test suite covering the package's functionality
  and connected it to continuous integration, so that every change
  was automatically checked and code coverage was tracked over time.
- Wrote and published tutorial documentation (in the form of two
  worked guides) demonstrating how to use the package's functions
  and how the underlying data framework operates.
- Authored a short companion paper describing the package, the
  problem it solves, and its relationship to the underlying dataset
  project; this paper was submitted to, reviewed by, and accepted
  into a peer-reviewed open-source software journal.
- Submitted the finished package to the central public repository
  for this programming language's packages, iterating through
  several rounds of reviewer feedback before acceptance, and
  published an automatically generated documentation website.
- After the initial public release, carried out a small number of
  maintenance passes: fixing a bug in how certain file names were
  interpreted, and later refreshing outdated build/automation
  configuration, correcting package metadata, and issuing an updated
  release to the public package repository.

## Tools and technologies used

- The R programming language, with data-handling code written in the
  tidyverse style/ecosystem
- A columnar file format (Apache Parquet) and the associated
  in-memory analytics framework (Apache Arrow), used to query
  larger-than-memory data efficiently
- Cloud object storage (Amazon S3) for hosting the converted dataset
  publicly
- A web-application framework (Shiny) for the interactive
  filtering/visualization tool, alongside supporting mapping and
  plotting libraries
- An automated testing framework and code-coverage measurement
  tooling
- Continuous integration/automation pipelines (GitHub Actions) for
  running checks, tests, and building documentation on every change
- An auto-generated documentation website
- Git/GitHub for version control and collaboration
- Peer-reviewed open-source software publishing conventions
  (structured paper with bibliography, submitted to a software
  journal)

## Role within the broader project

This repository functions as the data-access layer for a larger
research initiative studying extreme sea levels, tides, and storm
surges, funded by Science Foundation Ireland. Rather than performing
the oceanographic or statistical analysis itself, it solves a
prerequisite problem shared by anyone working with this dataset:
getting the right subset of a very large, remotely hosted archive
into a usable form efficiently. By publishing this work as a
standalone, citable, peer-reviewed piece of software on a major
public package repository, the project turned a piece of internal
research tooling into a reusable public contribution that other
researchers outside the project can also rely on, extending the
project's impact beyond its own analyses.

## Approximate timeline

- **June 2023** — Project started: initial setup of the repository
  and its basic structure.
- **July–August 2023** — Bulk of the core development effort (the
  large majority of all recorded activity in this repository).
  During this period the main functionality, the automated tests,
  the tutorial documentation, and the companion paper were all
  written.
- **October 2023** — Focused push to prepare the package for
  submission to the public package repository, responding to
  reviewer feedback and polishing documentation and examples.
- **December 2023** — A couple of small follow-up fixes shortly
  after initial publication.
- **July 2026** — A cluster of maintenance-only changes, following a
  gap of roughly two and a half years with no activity. These
  updates addressed outdated automation configuration, corrected
  package metadata, and produced a refreshed release submission.
  This later burst is routine housekeeping rather than a
  continuation of the original development effort.
