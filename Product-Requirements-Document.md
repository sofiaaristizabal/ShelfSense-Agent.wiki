
# Product Requirements Document (PRD)

**Product:** ShelfSense-Agent — Inventory Counting and Traceability System Using Computer Vision

**Living Document:** This PRD evolves as the team validates assumptions, develops new functionalities, and receives feedback. It represents the product vision, requirements, and expected capabilities rather than a list of exclusively completed features.

## 1. Project Information

**Team:** Team 2 — ShelfSense-Agent

**Participants:**
- Sofia Aristizabal
- Miguel Fonseca
- Juan Felipe Gomez
- Valentina Roman

**Status:** Sprint 7 — In Progress

**Target Release:** November 2026

**Product:** Inventory Counting and Traceability System

**Repository:** https://github.com/sofiaaristizabal/ShelfSense-Agent

**Product Backlog:** https://github.com/users/sofiaaristizabal/projects/1

## 2. Product Purpose

ShelfSense-Agent aims to simplify inventory counting and movement traceability in warehouses through computer vision and an integrated software platform.

The product addresses two main operational challenges: the time and human error associated with manual inventory counting, and the limited visibility of item movements within a warehouse.

The system uses computer vision to analyze visual information from sources such as security cameras, live video, uploaded images, and uploaded videos. Smart glasses may be considered as an additional source in future developments.

The product is designed to progressively provide the following capabilities:

1. Identify inventory items through computer vision.
2. Automatically count visible inventory items.
3. Allow users to review and correct detection results.
4. Maintain updated inventory information.
5. Detect movements involving inventory items.
6. Determine whether an item was taken or returned.
7. Associate movements with inventory items, timestamps, and warehouse zones.
8. Identify registered employees when applicable.
9. Maintain historical records of inventory movements.
10. Detect important inventory conditions, such as stockouts.
11. Provide alerts and notifications when relevant.
12. Present inventory information through an integrated dashboard and visual interface.

An intelligent agent is intended to connect automated detection and inventory information with user interaction, supporting the verification and interpretation of results.

The product does not primarily focus on physically organizing warehouses. User interviews identified inventory counting and movement traceability as more significant operational needs.

**Product Goal:** Reduce manual inventory effort, improve inventory accuracy, and provide reliable visibility into inventory movements through computer vision, automation, and an accessible user interface.

## 3. Problem Statement

Warehouse inventory management frequently depends on manual processes that require considerable time and effort and are vulnerable to human error.

The main problems identified are:

### 3.1 Manual Inventory Counting

Warehouse employees often need to count items individually to determine available quantities.

This process is repetitive, time-consuming, and susceptible to errors that can affect inventory reliability.

### 3.2 Limited Movement Traceability

When an inventory item is taken or returned, warehouse personnel may not have sufficient information to determine:

- Which item was moved.
- Whether the item was taken or returned.
- Who performed the movement.
- When the movement occurred.
- Which warehouse zone was involved.

This lack of traceability makes it difficult to investigate inventory discrepancies and understand how inventory levels change over time.

### 3.3 Late Identification of Inventory Issues

Stock discrepancies and stockouts may remain unnoticed until employees manually inspect the warehouse or attempt to retrieve an unavailable item.

This delays operational responses and reduces inventory visibility.

### 3.4 Fragmented Inventory Information

Inventory quantities, employee records, movement information, and detection results may exist in separate systems or manual records.

Without an integrated platform, supervisors may struggle to obtain a reliable overview of warehouse operations.

### 3.5 Uncertain Automated Detection Results

Computer vision models can produce incorrect or low-confidence results due to factors such as lighting, occlusion, camera angles, and similarities between objects.

Warehouse personnel need mechanisms to review, validate, and correct results before using them as reliable inventory information.

ShelfSense-Agent addresses these problems by combining visual detection, inventory information, movement traceability, and human verification in a unified system.

## 4. User Problem / Desired Outcome

### User Problem

Warehouse workers and supervisors need a faster and more reliable way to know how many inventory items are available and understand what happens to those items over time.

Traditional inventory management requires repetitive manual counting and does not always provide sufficient information about item movements.

Although computer vision can automate parts of the process, users must also be able to review uncertain detections and correct errors to maintain reliable inventory records.

### Desired Outcome

ShelfSense-Agent aims to provide a centralized inventory management experience that combines automatic visual detection, inventory tracking, and user verification.

The expected outcomes are:

- Reduce time spent manually counting inventory.
- Minimize errors in inventory identification and counting.
- Improve visibility into available inventory quantities.
- Track items taken from or returned to the warehouse.
- Associate movements with relevant items, timestamps, warehouse zones, and identifiable registered employees.
- Allow users to review low-confidence results.
- Enable correction of incorrect detections.
- Provide access to updated inventory information.
- Support real-time image detection through camera integration.
- Facilitate operational decisions through dashboards and historical information.

The desired outcome is not simply an AI-powered inventory system.

**The primary outcome is less manual work, fewer inventory errors, and greater visibility and traceability of warehouse operations.**

## 5. Target Users

### 5.1 Warehouse Worker

A person who physically handles inventory items.

**Typical needs:**
- Quickly determine available inventory quantities.
- Avoid repetitive manual counting.
- Record or verify inventory changes.
- Review computer vision results.
- Correct inaccurate detections.
- Interact with the system through an accessible interface.

### 5.2 Warehouse Supervisor

A person responsible for monitoring warehouse operations and inventory information.

**Typical needs:**
- Monitor current inventory levels.
- Review inventory movements.
- Identify which registered employee was involved in a movement when applicable.
- Investigate inventory discrepancies.
- Monitor stockouts.
- Access historical movement records.
- Receive relevant alerts and notifications.

### 5.3 System Administrator

A person responsible for configuring the system and maintaining operational information.

**Typical needs:**
- Manage registered employees.
- Maintain the inventory catalog.
- Configure logical warehouse zones.
- Manage users and permissions.
- Maintain the information required by the system.

## 6. Business Objectives

ShelfSense-Agent is designed to demonstrate value in five areas.

### Objective 1 — Reduce Manual Inventory-Counting Effort

Reduce the time warehouse personnel spend manually identifying and counting inventory items.

### Objective 2 — Improve Inventory Visibility

Provide supervisors with accessible inventory information without requiring continuous manual inspections.

### Objective 3 — Improve Movement Traceability

Provide historical records that describe inventory movements, including relevant items, movement types, timestamps, warehouse zones, and associated employees when identifiable.

### Objective 4 — Detect Important Inventory Conditions Earlier

Support the identification of inventory discrepancies, stockouts, and other relevant conditions.

### Objective 5 — Validate Computer Vision for Inventory Management

Evaluate whether computer vision can provide sufficiently accurate and useful inventory information within the project's target environment.

## 7. Strategic Fit

ShelfSense-Agent focuses on a specific and validated warehouse problem rather than attempting to automate every warehouse operation.

Its initial strategic priorities are:

1. Automated inventory counting.
2. Inventory movement traceability.
3. Inventory verification and correction.
4. Actionable inventory monitoring and alerts.

Physical warehouse organization and autonomous warehouse robotics are not primary objectives.

This focused scope enables the team to develop and validate a practical inventory solution incrementally.

## 8. Assumptions

The following assumptions guide product development:

1. Images and videos can be processed using a server or cloud environment.
2. The system does not need to operate completely offline.
3. The initial MVP will support a limited catalog of inventory items.
4. Inventory items must be visually distinguishable for accurate recognition.
5. Employees recognized by the system must be registered beforehand.
6. Employee consent and applicable privacy requirements must be addressed before facial recognition is used.
7. Warehouse locations can initially be represented using logical zones.
8. Existing cameras or simulated visual sources will be used.
9. Physical camera installation is not included in the project.
10. Computer vision performance depends on lighting, camera placement, image quality, occlusion, and item appearance.
11. Automated detections may require human verification and correction.
12. Real-time detection requires coordination between the camera, detection model, backend, and frontend.
13. The MVP will prioritize a controlled inventory environment before expanding to more complex scenarios.

## 9. Product Scope

### In Scope

The product scope includes:

- User authentication and authorization.
- Inventory catalog management.
- Employee registration.
- Logical warehouse zone management.
- Image-based inventory analysis.
- Automatic inventory item identification.
- Automatic item counting.
- Manual detection review and correction.
- Inventory information updates.
- Video-based inventory analysis.
- Live camera integration.
- Inventory movement detection.
- Identification of items taken or returned.
- Movement timestamps.
- Movement association with inventory items.
- Movement association with warehouse zones.
- Registered employee identification.
- Handling of unrecognized individuals.
- Inventory movement history.
- Stockout detection.
- Inventory-related alerts.
- Notifications.
- Inventory dashboard.
- Historical inventory information.
- Visual interaction with the ShelfSense-Agent.

These capabilities belong to the product's intended scope and are not necessarily all completed.

### Out of Scope

The following functionalities are excluded from the current product scope:

- Physical installation of cameras.
- Development of smart glasses hardware.
- Edge or embedded AI optimization.
- Product quality inspection.
- Manufacturing defect detection.
- Retail-style planogram enforcement.
- Automatic purchase-order generation.
- Automatic inventory replenishment.
- General-purpose recognition of unknown individuals.
- General-purpose facial recognition.
- Fully autonomous warehouse robotics.
- Automatic physical relocation of inventory.

## 10. Product Epics

### EP-00 — Access & Administration

Allow authorized users to access and configure the system securely.

### EP-01 — Inventory Setup

Establish and maintain the inventory information required by the system.

### EP-02 — Visual Inventory Counting

Identify and count inventory items using computer vision.

### EP-03 — Inventory Verification

Allow users to review, validate, and correct automated detection results.

### EP-04 — Inventory State

Maintain an accessible and reliable representation of current inventory.

### EP-05 — Movement Tracking

Detect and record inventory movements, including items taken or returned.

### EP-06 — Employee Identification

Identify registered employees associated with inventory movements and handle unrecognized individuals.

### EP-07 — Movement History

Provide historical information about inventory movements.

### EP-08 — Inventory Alerts

Detect important inventory conditions, including potential stockouts.

### EP-09 — Dashboard & Notifications

Present inventory information, alerts, and relevant results through an accessible interface.

### EP-10 — Additional Visual Sources

Expand inventory analysis through videos, live cameras, and other supported visual sources.

## 11. Sprint 7 Focus

Sprint 7 focuses on integrating the ShelfSense-Agent with a visual interface in the frontend and updating the camera implementation to support real-time image detection.

The sprint emphasizes:

- Agent integration with the frontend.
- Visual interaction with the agent.
- Real-time camera-based detection.
- Detection review and correction.
- Inventory movement tracking and traceability.
- Handling unrecognized individuals.

The related user stories include:

### Detection Review and Correction

- [#51 — Review Low-Confidence Results](https://github.com/sofiaaristizabal/ShelfSense-Agent/issues/51)
- [#52 — Mark a Detection as Incorrect](https://github.com/sofiaaristizabal/ShelfSense-Agent/issues/52)
- [#54 — Correct the Detected Item Type](https://github.com/sofiaaristizabal/ShelfSense-Agent/issues/54)
- [#55 — Review the Final Inventory Result](https://github.com/sofiaaristizabal/ShelfSense-Agent/issues/55)

### Movement Detection and Traceability

- [#63 — Detect an Item Movement](https://github.com/sofiaaristizabal/ShelfSense-Agent/issues/63)
- [#64 — Determine Whether an Item Was Taken or Returned](https://github.com/sofiaaristizabal/ShelfSense-Agent/issues/64)
- [#65 — Associate a Movement with an Inventory Item](https://github.com/sofiaaristizabal/ShelfSense-Agent/issues/65)
- [#66 — Record the Time of a Movement](https://github.com/sofiaaristizabal/ShelfSense-Agent/issues/66)
- [#67 — Associate a Movement with a Warehouse Zone](https://github.com/sofiaaristizabal/ShelfSense-Agent/issues/67)

### Employee Identification

- [#70 — Handle an Unrecognized Person](https://github.com/sofiaaristizabal/ShelfSense-Agent/issues/70)

The implementation and acceptance status of each user story should be verified in the product backlog.

## 12. Future Work

The following areas may be addressed in future iterations depending on Sprint 7 results and project priorities:

1. Improve the reliability of real-time object detection.
2. Optimize camera performance and processing latency.
3. Improve agent responses and frontend interactions.
4. Strengthen detection verification and correction workflows.
5. Improve inventory movement tracking accuracy.
6. Expand testing across warehouse conditions.
7. Validate system performance with additional inventory items.
8. Improve historical information and operational monitoring.
9. Strengthen integration testing across system components.
10. Collect user feedback and refine the inventory management experience.

## 13. Related Documentation

- **Project Wiki:** https://github.com/sofiaaristizabal/ShelfSense-Agent/wiki
- **Sprint Goals:** https://github.com/sofiaaristizabal/ShelfSense-Agent/wiki/Sprint-Goals
- **Definition of Done:** https://github.com/sofiaaristizabal/ShelfSense-Agent/wiki/Definition-of-Done-(DoD)
- **Product Backlog:** https://github.com/users/sofiaaristizabal/projects/1
- **GitHub Repository:** https://github.com/sofiaaristizabal/ShelfSense-Agent
