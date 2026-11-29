---
title: Fragium
slug: fragium
description: "A Python command-line tool for looking up publicly documented vulnerabilities by CVE ID, using the NVD API and Pydantic data models."
technologies: [Python, Requests, Pydantic, NVD API]
status: Active Development
category: Software / security research
repository: https://github.com/CyberSteveon/Fragium
featured: false
order: 0
visual: vulnerability
image:
  src: /images/projects/fragium-result.png
  alt: Fragium terminal showing a lookup of CVE-2021-44228 with its publication date, analyzed status, and vulnerability description.
---

## From a CVE identifier to vulnerability details

Fragium is an open-source vulnerability research tool in early development. Its current command-line workflow accepts a CVE identifier, retrieves the matching record from the National Vulnerability Database, and displays its identifier, publication date, status, and description.

It looks up publicly documented vulnerabilities. It does not scan a device or determine whether a particular system is affected.

## The command-line workflow

The screenshots show Fragium starting with a CVE prompt and returning the record for CVE-2021-44228. The result includes the NVD description and status for that lookup; it is not an assessment of the machine running Fragium.

[![Fragium running in a terminal and prompting for a CVE identifier.](/images/projects/fragium-prompt.png)](/images/projects/fragium-prompt.png)

[View the prompt screenshot at full size](/images/projects/fragium-prompt.png). The completed lookup is shown below with a full-size image link.

## How the lookup works

1. Validate the input against the CVE identifier format before making a request.
2. Query the NVD CVE API 2.0 through a dedicated Requests client with a ten-second timeout.
3. Map the returned record into a Pydantic vulnerability model.
4. Display the result in the terminal, or report invalid input, a missing record, or a request failure.

## Separating responsibilities

The Python modules separate the command-line entry point, input validation, HTTP client, lookup service, and data model. This keeps the NVD request separate from the presentation layer and gives future interfaces a lookup service to build on.

The current model focuses on a small set of fields rather than exposing the full NVD response. This makes the initial workflow easier to follow while leaving more detailed analysis for later iterations.

## Current scope and next steps

The repository implements the initial lookup workflow. Automated tests, richer vulnerability analysis, additional intelligence sources, exploitation-status tracking, local storage and caching, a REST API, and a graphical interface remain on the roadmap.

The next useful improvements are test coverage and more resilient response handling, including explicit description-language selection and validation of unexpected API responses. Fragium is intended for defensive research and learning; the current version is a foundation for further development.
