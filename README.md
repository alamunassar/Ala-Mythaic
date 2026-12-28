MITHAQ-Lab

From Promises to Verifiable Solar Engineering

MITHAQ-Lab is a prototype platform designed to organize the technical review of solar energy systems by comparing promised equipment specifications with recorded installed equipment, performing deterministic electrical calculations, identifying discrepancies and missing information, and documenting review results.

«Core principle: Do not hide discrepancies, do not guess missing data, and do not replace evidence with assumptions.»

<p align="center">
  <a href="https://mythaic.ala-mythaic.workers.dev/">
    <strong>Explore the Prototype</strong>
  </a>
</p>---

Overview

Solar energy projects involve multiple components, technical specifications, quotations, datasheets, and installation records.

However, the equipment recorded as installed may differ from what was originally promised. Important technical parameters may also be missing from equipment documentation.

Reviewing these details manually can be time-consuming and makes it difficult to connect every conclusion to its source, input data, and calculation.

MITHAQ-Lab addresses this challenge through a structured workflow that connects equipment comparison, engineering calculations, and technical documentation.

The platform is intended to support engineers and solar energy technicians in conducting more organized and traceable preliminary reviews.

The Problem

Solar system verification can face several challenges:

- Installed solar panels, inverters, or batteries may differ from the agreed specifications.
- Important electrical parameters may be missing from equipment datasheets.
- Project evidence may be scattered across quotations, technical documents, photographs, and measurement records.
- Manual calculations and comparisons can make technical reviews slower and harder to reproduce.
- Missing information may lead to assumptions if uncertainty is not clearly identified.

MITHAQ-Lab aims to make these issues visible and easier to document.

Key Features

1. Equipment Comparison

The prototype organizes promised and recorded installed equipment specifications, including:

- Solar panels.
- Inverters.
- Batteries.

Comparison results use four classifications:

Status| Meaning
"MATCH"| The recorded specifications match the expected specifications.
"MISMATCH"| A discrepancy has been identified.
"WARNING"| A condition requires additional attention.
"NOT VERIFIED"| Available information is insufficient for verification.

2. Deterministic Engineering Calculation Engine

MITHAQ-Lab includes a TypeScript-based calculation engine designed to perform electrical checks independently of the AI language model.

The calculation process uses structured inputs, defined equations, and technical limits.

The prototype includes checks involving:

- Open-circuit voltage (Voc).
- Maximum power voltage (Vmp).
- Short-circuit current (Isc).
- DC/AC ratio.
- Additional checks when the required technical parameters are available.

Results are classified as:

- "PASS"
- "FAIL"
- "INSUFFICIENT DATA"

The system is designed to show the inputs, equations, limits, and resulting classifications so that calculations can be reviewed.

3. Measurement Documentation

The prototype supports recording measurements with technician information and source notes.

This helps distinguish recorded information from assumptions and makes the review process easier to trace.

4. PDF Reporting

The reporting workflow brings important project information together, including:

- Project information.
- Equipment comparison results.
- Engineering inputs and calculations.
- Failed checks and missing information.
- Recorded measurements.

The objective is to provide a structured report that can be reviewed and referenced later.

How It Works

The prototype follows a structured five-stage workflow:

1. Project Registration — Enter the project's basic information.
2. Specification Entry — Record the promised and installed equipment specifications.
3. Validation and Comparison — Check required fields, data types, units, and equipment differences.
4. Engineering Verification — Run deterministic calculations using the available technical data.
5. Documentation — Record measurements and generate a reviewable report.

The result is not simply a pass-or-fail judgment. It also identifies what matched, what differed, and what could not be verified.

Technical Architecture

One of the main design principles of MITHAQ-Lab is the separation of deterministic engineering calculations from AI-assisted interpretation.

The architecture is organized around three conceptual layers:

1. Structured Data Layer

Organizes project and equipment information, including technical values, units, and available source information.

2. Engineering Calculation Layer

Uses deterministic TypeScript logic to perform calculations and evaluate defined technical limits.

3. Interpretation Layer

Intended to help summarize results and explain missing information through AI-assisted interpretation when the integration is enabled.

Engineering Integrity

The AI component is not intended to modify engineering calculation results or invent equipment specifications and measurements.

Engineering calculations remain separate, reproducible, and reviewable.

The Gemini integration and response testing remain part of the development work and are not presented as completed functionality in the current prototype.

Internal Testing Results

The project presentation documents the following results from internal test sets:

Test Category| Result
Engineering Calculations| 28 / 28
Equipment Discrepancy Detection| 19 / 20
Missing-Data Classification| 18 / 20
Equipment Data Extraction| 18 / 20

These results describe the prototype's behavior on the internal test sets used during development.

They do not represent independent field validation or guarantee performance across all real-world solar installations.

Demonstration Scenario

The project presentation includes a simulated commercial solar installation scenario to demonstrate the comparison and calculation workflow.

For example, the scenario identifies differences between promised and recorded equipment specifications, including:

- Solar panel rated power.
- Inverter rated capacity.
- Battery quantity and total capacity.

It also demonstrates how the calculation engine can classify electrical checks as "PASS", "FAIL", or "INSUFFICIENT DATA".

Important: The demonstration scenario and its measurements are simulated. They should not be interpreted as evidence from a verified field installation.

Limitations and Responsible Use

MITHAQ-Lab is an experimental prototype and a preliminary technical review support tool.

Its current limitations include:

- The demonstration data and measurements are simulated.
- Extensive documented field testing has not yet been completed.
- The prototype does not provide official electrical certification or safety approval.
- Results depend on the accuracy and completeness of the entered specifications.
- Missing technical parameters can prevent certain calculations from being completed.
- Passing an individual electrical check does not establish that an entire solar installation is safe, compliant, or correctly installed.

The platform is not a replacement for professional engineering judgment, physical inspection, applicable electrical standards, or qualified technical review.

A qualified engineer must review the available evidence and make the final technical decision.

Future Development

The next development priorities include:

- Completing and testing the Gemini integration.
- Expanding input validation and error-handling tests.
- Testing PDF reports against additional scenarios.
- Improving equipment specification coverage using documented manufacturer datasheets.
- Preserving the source and version of technical specifications.
- Improving the user experience and explanation of technical results.
- Conducting limited field trials using documented real-world data.

Mobile applications, user authentication, and direct integration with physical measurement devices are not part of the current prototype scope.

Technology Stack

The repository's package manifest includes technologies and dependencies from the following ecosystem:

- TypeScript
- React
- Vite
- Express
- Google GenAI SDK

The presence of a dependency does not necessarily mean that its corresponding integration is fully implemented or enabled in the current prototype.

Project Background

MITHAQ-Lab was developed as part of SHIRAA 2026 – Arab AI Hackathon, under the Arabic-Language AI track.

Detail| Information
Project| MITHAQ-Lab
Team| AquaMind
Event| SHIRAA 2026 – Arab AI Hackathon
Track| Arabic-Language AI
Duration| 31 October – 12 December 2026

The project was developed from an initial idea into an experimental prototype during the hackathon.

Founder and Team Leadership

Ala Nabil Nasser Mohammed Munassar
Founder of MITHAQ-Lab and Team Leader of AquaMind.

Initiated the project idea and led the team's work toward developing a prototype focused on solar equipment verification, deterministic engineering calculations, discrepancy identification, and technical documentation.

The project reflects an interest in applying software engineering and artificial intelligence to practical technical challenges.

Links

- Live Prototype: https://mythaic.ala-mythaic.workers.dev/
- GitHub Repository: https://github.com/alamunassar/Ala-Mythaic

---

<p align="center">
  <strong>MITHAQ-Lab</strong><br>
  From Promises to Verifiable Solar Engineering.
  <br><br>
  Compare. Calculate. Verify. Document.
</p>


---

## Project Screenshots

The following screenshots showcase the MITHAQ-Lab prototype and its main interface and workflow.

<p align="center">
  <img src="./Screenshot_٢٠٢٦١٢٢٩-٠٢٠٥٢٢.png" width="48%" />
  <img src="./Screenshot_٢٠٢٦١٢٢٩-٠٢٠٥٢٨.png" width="48%" />
</p>

<p align="center">
  <img src="./Screenshot_٢٠٢٦١٢٢٩-٠٢٠٥٤٨.png" width="48%" />
  <img src="./Screenshot_٢٠٢٦١٢٢٩-٠٢٠٥٥٦.png" width="48%" />
</p>

<p align="center">
  <img src="./Screenshot_٢٠٢٦١٢٢٩-٠٢٠٦٠١.png" width="48%" />
  <img src="./Screenshot_٢٠٢٦١٢٢٩-٠٢٠٦٠٥.png" width="48%" />
</p>

<p align="center">
  <img src="./Screenshot_٢٠٢٦١٢٢٩-٠٢٠٦١٠.png" width="48%" />
  <img src="./Screenshot_٢٠٢٦١٢٢٩-٠٢٠٦١٥.png" width="48%" />
</p>

<p align="center">
  <img src="./Screenshot_٢٠٢٦١٢٢٩-٠٢٠٦٣٠.png" width="48%" />
  <img src="./Screenshot_٢٠٢٦١٢٢٩-٠٢٠٦٣٤.png" width="48%" />
</p>

<p align="center">
  <img src="./Screenshot_٢٠٢٦١٢٢٩-٠٢٠٦٣٦.png" width="65%" />
</p>
