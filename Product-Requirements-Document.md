# **Product Requirements Document (PRD)**
Inventory Counting and Traceability System Using Computer Vision

Living document: This PRD should evolve as the team learns from users, validates assumptions, and receives feedback. It should not be treated as a fixed specification.

## **1. Project Information**
Participants: Valentina Roman, Miguel Fonseca, Juan Felipe Gomez, Sofia Aristizabal

Status: Definition / Pre-Sprint 0

Target Release: November 2026

Product: Inventory Counting and Traceability System

## **2. Product Purpose**
The product aims to help warehouse personnel reduce the time and human error associated with manually counting inventory and tracking the movement of warehouse items.
The system will use computer vision to analyze images and video from sources such as:
* Security cameras
* Smart glasses
* User-uploaded images
* User-uploaded video

The system will progressively provide the ability to:
1. Identify inventory items in visual data.
2. Count visible units of inventory.
3. Allow users to review and correct results.
4. Maintain an up-to-date inventory record.
5. Track when items are taken or returned.
6. Identify registered employees involved in movements.
7. Maintain a historical record of inventory movements.
8. Detect relevant inventory conditions such as stockouts.
9. Notify users when an important inventory condition occurs.
10. Provide dashboards and historical information to help supervisors make decisions.

The product is not primarily intended to organize the physical warehouse. Interviews indicated that manual inventory counting and lack of visibility into item movements are more significant pain points.

## **3. Problem Statement**
Warehouse personnel currently experience several problems when managing inventory.
**Problem 1 — Manual counting**
Inventory must often be counted manually, item by item. This consumes time and creates opportunities for human error.
**Problem 2 — Lack of movement traceability**
When an employee takes or returns an item, it may be difficult to determine:
* Who moved it
* What item was moved
* When the movement happened
* Where the item came from
* Where it was taken
**Problem 3 — Late awareness of stockouts**
A warehouse supervisor may not discover that an item has run out until someone manually checks the inventory or the item is needed for an operation.
**Problem 4 — Fragmented information**
Information about inventory, employees, movements, and alerts may not exist in one place, making it difficult to understand the current state of the warehouse.

## **4. User Problem / Desired Outcome**
The core user need is:
_Warehouse personnel need a faster and more reliable way to know how many items they have and understand what happens to those items over time, without manually counting and recording every movement._
The desired outcome is not simply “AI-powered inventory.”
The desired outcome is:
_Less manual counting, fewer inventory errors, and better visibility into inventory movements._

## **5. Target Users**
**5.1 Warehouse Worker**
The person who physically handles inventory.
Typical needs:
* Quickly know how many items are available.
* Avoid manually counting large quantities.
* Record or verify inventory changes.
* Correct incorrect system results.

**5.2 Warehouse Supervisor**
Responsible for monitoring inventory operations.
Typical needs:
* Know current inventory levels.
* Know who moved an item.
* Investigate inventory discrepancies.
* Monitor stockouts.
* Review historical movements.
* Receive important alerts.

**5.3 System Administrator**
Responsible for configuring the system and maintaining business information.
Typical needs:
* Manage employees.
* Manage inventory items.
* Configure warehouse zones.
* Configure user permissions.
* Maintain the information required by the system.

## **6. Business Objectives**
The product should demonstrate measurable value in the following areas:
**Objective 1 — Reduce manual inventory-counting effort**
Users should spend less time manually counting inventory.
**Objective 2 — Improve inventory visibility**
Supervisors should be able to determine the current inventory state without manually reviewing every physical item.
**Objective 3 — Improve movement traceability**
The system should provide a historical record of inventory movements.
**Objective 4 — Detect important inventory conditions earlier**
The system should notify users when defined inventory conditions occur, particularly stockouts.
**Objective 5 — Validate the usefulness of computer vision for warehouse inventory**
The MVP should determine whether computer vision can provide sufficiently useful inventory information in the project's target environment.

## **7. Strategic Fit**
The product focuses on a specific warehouse pain point rather than attempting to automate the entire warehouse.
The initial strategic focus is:
_Inventory counting + movement traceability + actionable alerts._
Physical warehouse organization is deliberately not the primary focus.
This keeps the MVP centered on the problem validated through user interviews.

## **8. Assumptions**
The following assumptions currently influence product planning.
1. Images and video can be processed on a server or cloud environment.
2. The system does not need to operate completely offline.
3. The MVP will begin with a limited catalog of inventory items.
4. Items can be visually distinguished sufficiently for computer vision models to identify them.
5. Employees whose identities are recognized by the system will be registered beforehand.
6. Employee consent and applicable privacy requirements must be addressed before facial recognition is used.
7. Warehouse locations can initially be represented as logical zones rather than detailed physical maps.
8. Existing cameras or simulated image/video sources will be used for the project.
9. The project does not include physical camera installation.
10. Computer vision performance will depend on image quality, lighting, camera position, occlusion, and item appearance.
11. The MVP will initially focus on a controlled set of inventory items rather than attempting to recognize every possible warehouse object.

## **9. Product Scope**
**In Scope**
* User authentication and authorization.
* Inventory catalog.
* Employee registration.
* Logical warehouse zones.
* Image-based inventory analysis.
* Automatic item identification.
* Automatic item counting.
* Manual verification and correction.
* Inventory updates.
* Video-based analysis.
* Movement detection.
* Registered employee identification.
* Movement history.
* Stockout detection.
* Location-related alerts.
* Notifications.
* Inventory dashboard.
* Historical inventory information.

**Out of Scope**
The following are intentionally excluded from the current product scope:
* Physical installation of cameras.
* Hardware development for smart glasses.
* Edge/embedded AI optimization.
* Product quality inspection.
* Detection of manufacturing defects.
* Retail-style planogram enforcement.
* Automatic purchase-order generation.
* Automatic inventory replenishment.
* Recognition of unknown members of the public.
* General-purpose facial recognition.
* Fully autonomous warehouse robotics.
* Automatic physical relocation of inventory.

## **10. Product Epics**

**EP-00**
Access & Administration: Allow authorized users to securely access and configure the system.

**EP-01**
Inventory Setup: Establish the inventory information required for the system to understand warehouse items.

**EP-02**
Visual Inventory Counting: Allow users to obtain inventory counts from visual information.

**EP-03**
Inventory Verification: Allow users to review, understand, and correct computer-vision results.

**EP-04**
Inventory State: Maintain a usable representation of current inventory.

**EP-05**
Movement Tracking: Record when inventory items are taken or returned.

**EP-06**
Employee Identification: Identify registered employees involved in inventory movements.

**EP-07**
Movement History: Allow users to investigate historical inventory movements.

**EP-08**
Inventory Alerts: Detect important inventory conditions such as stockouts.

**EP-09**
Dashboard & Notifications: Present inventory information and alerts in an actionable way.

**EP-10**
Additional Visual Sources: Expand inventory analysis from images to video and other supported sources.


