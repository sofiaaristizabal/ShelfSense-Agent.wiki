
# Sprint Goals

This page documents the objectives established for each development sprint of the ShelfSense-Agent project.

The project follows an incremental development approach, progressively integrating computer vision, inventory management, backend services, frontend components, and intelligent agent capabilities.

## Sprint 1

**Goal:** Refine the product backlog by breaking down user stories into smaller and more specific stories, rewriting the product goal, and translating the project documentation into English.

**Focus:**
- Product backlog refinement.
- User story clarification.
- Product goal improvement.
- Documentation standardization.

## Sprint 2

**Goal:** Prepare the dataset required for computer vision model training by collecting more than 600 images of the inventory items that the system will identify.

**Focus:**
- Inventory item image collection.
- Dataset preparation.
- Image organization for model training.

## Sprint 3

**Goal:** Develop a computer vision model capable of identifying the project's specific inventory items.

The sprint includes labeling the collected images, augmenting the dataset, training the model, and evaluating its performance.

**Focus:**
- Image annotation.
- Dataset augmentation.
- Model training.
- Model performance evaluation.

## Sprint 4

**Goal:** Identify and count inventory items and detect faces in live video by developing a facial detection system and integrating it with the existing object detection model and camera.

**Focus:**
- Live camera integration.
- Inventory item detection and counting.
- Facial detection.
- Integration of visual detection components.

## Sprint 5

**Goal:** Integrate a functional API that retrieves inventory information from the database and connects it with the dashboard.

**Focus:**
- API integration.
- Database information retrieval.
- Dashboard connectivity.
- Backend and frontend communication.

## Sprint 6

**Goal:** Integrate the image detection model, API, backend, frontend, and login functionality to establish a unified system ecosystem.

**Focus:**
- Computer vision model integration.
- API and backend integration.
- Frontend integration.
- Authentication and login.
- Communication between system components.

## Sprint 7

**Goal:** Implement the ShelfSense-Agent and integrate its visual interface into the frontend, while updating the camera implementation to support real-time image detection.

**Focus:**
- Intelligent agent integration.
- Visual interface for agent interaction.
- Updated real-time camera implementation.
- Real-time image detection.
- Inventory detection review and correction.
- Inventory movement tracking.
- Movement traceability.
- Handling unrecognized individuals.

### Sprint 7 User Stories

The following user stories are included in the Sprint 7 backlog.

#### Detection Review and Correction

- [#51 — Review Low-Confidence Results](https://github.com/sofiaaristizabal/ShelfSense-Agent/issues/51)
- [#52 — Mark a Detection as Incorrect](https://github.com/sofiaaristizabal/ShelfSense-Agent/issues/52)
- [#54 — Correct the Detected Item Type](https://github.com/sofiaaristizabal/ShelfSense-Agent/issues/54)
- [#55 — Review the Final Inventory Result](https://github.com/sofiaaristizabal/ShelfSense-Agent/issues/55)

#### Movement Detection and Traceability

- [#63 — Detect an Item Movement](https://github.com/sofiaaristizabal/ShelfSense-Agent/issues/63)
- [#64 — Determine Whether an Item Was Taken or Returned](https://github.com/sofiaaristizabal/ShelfSense-Agent/issues/64)
- [#65 — Associate a Movement with an Inventory Item](https://github.com/sofiaaristizabal/ShelfSense-Agent/issues/65)
- [#66 — Record the Time of a Movement](https://github.com/sofiaaristizabal/ShelfSense-Agent/issues/66)
- [#67 — Associate a Movement with a Warehouse Zone](https://github.com/sofiaaristizabal/ShelfSense-Agent/issues/67)

#### Employee Identification

- [#70 — Handle an Unrecognized Person](https://github.com/sofiaaristizabal/ShelfSense-Agent/issues/70)

### Expected Sprint 7 Outcome

The expected outcome is an integrated ShelfSense-Agent experience in which users can interact with the agent through the frontend while the camera supports real-time inventory image detection.

The sprint also addresses user stories related to reviewing uncertain detections, correcting inaccurate results, and improving the traceability of inventory movements.

The completion of each functionality must be validated against its acceptance criteria and the project's Definition of Done.

## Related Links

- **Product Requirements Document:** https://github.com/sofiaaristizabal/ShelfSense-Agent/wiki/Product-Requirements-Document
- **Definition of Done:** https://github.com/sofiaaristizabal/ShelfSense-Agent/wiki/Definition-of-Done-(DoD)
- **Product Backlog:** https://github.com/users/sofiaaristizabal/projects/1
- **GitHub Repository:** https://github.com/sofiaaristizabal/ShelfSense-Agent
