# Worked example: an epic ready for Jira

This page applies the `product-backlog` method to one request, to show the shape of the result. It is written by hand following the agent's instructions, not a recorded run. The real project writes these in Spanish.

> **Prompt:** use product-backlog to create the epic "customers with several cars book the right one", with its stories and tasks

## Summary
Customers can register several vehicles, and an appointment for the wrong one means the operator arrives prepared for another car. I propose one epic with two stories for the first release, one for later and one spike.

## E1 · KEY-?? Every appointment is for the right vehicle
- **Problem:** customers with more than one vehicle can book for the wrong one, and nobody notices until the operator arrives.
- **Outcome:** customers choose the vehicle on purpose, and customer and operator see the same one.
- **Success measure:** appointments corrected because of the vehicle. Starting point and target: to be defined by the Product Owner, because it is not measured today.
- **In scope:** choosing the vehicle when booking, seeing it in the appointment, changing it.
- **Out of scope:** registering vehicles, booking several vehicles in one appointment.
- **Stories:** S1 and S2 (first release), S3 (later).
- **Risk:** the price may depend on the vehicle. See SP1.

## S1 · KEY-?? Choose the vehicle when booking
- **As a** customer with several vehicles **I want** to choose which one the appointment is for **so that** the service is done on the car I need.
- **Value:** avoids visits for the wrong car.
- **Acceptance criteria:**
  1. **AC1:** **Given** I have a Mazda 3 and a Honda CR-V **when** I book choosing the CR-V **then** the confirmation shows "Honda CR-V" and its plates.
  2. **AC2:** **Given** I have two vehicles and have not chosen one **when** I try to confirm **then** I see "Choose a vehicle", the appointment is not created and the rest of my selection is kept.
  3. **AC3:** **Given** I have only one vehicle **when** I start a booking **then** it is already selected.
  4. **AC4:** **Given** I have no vehicles **when** I start a booking **then** I am asked to register one before I can choose a time.
  5. **AC5:** **Given** a vehicle that belongs to another customer **when** a booking is requested for it from my account **then** it is rejected and no appointment is created.
- **Edge cases:** double tap on confirm creates one appointment (covered by the existing booking story); vehicle of another customer (AC5).
- **Out of scope:** adding a vehicle in the middle of the booking.
- **Touches the database:** yes, appointments and the customer access policy.
- **Dependencies:** none.
- **Size:** M
- **Suggested branch:** `feature/KEY-??-choose-vehicle-when-booking`

**Subtasks**
- S1.1 Access policy: only the owner can book for a vehicle
- S1.2 Selection rules, with unit tests for none, one and several vehicles
- S1.3 Vehicle step in the booking screen, with empty and error states
- S1.4 QA run of AC1 to AC5

## S2 · KEY-?? The operator sees which vehicle to service
- **As an** operator **I want** to see the vehicle of each appointment **so that** I arrive with the right material.
- **Value:** the operator can prepare without calling the customer.
- **Acceptance criteria:**
  1. **AC1:** **Given** an appointment assigned to me for a Honda CR-V **when** I open it **then** I see its make, model, color and plates.
  2. **AC2:** **Given** an appointment assigned to another operator **when** I try to open it **then** I cannot see its vehicle or its customer.
  3. **AC3:** **Given** I am offline and had already opened the appointment **when** I open it again **then** I see the saved vehicle and the notice "Offline: this may be out of date".
- **Edge cases:** data of appointments that are not mine (AC2); no connection at the customer's address (AC3).
- **Out of scope:** contacting the customer from the app.
- **Touches the database:** yes, the operator access policy for vehicles.
- **Dependencies:** S1.
- **Size:** S
- **Suggested branch:** `feature/KEY-??-operator-sees-vehicle`

## S3 · KEY-?? Change the vehicle of an appointment
Later. To be written in full after SP1.

## SP1 · KEY-?? Does the price change with the vehicle?
- **Decision it unblocks:** whether S3 must recalculate the price.
- **Time box:** half a day (proposal, the team confirms).
- **Deliverable:** a written answer with the price rule per package.
- **Will not cover:** changing the prices.

## Assumptions and questions
- **Assumption:** plates are stored for every vehicle.
- **Question, blocks S3:** until how long before the appointment can the vehicle be changed? I recommend the same 24 hours used for cancelling.

## Jira table
| Ref | Type | Title | Parent | Blocked by | Ready |
|---|---|---|---|---|---|
| E1 | Epic | Every appointment is for the right vehicle | | | Yes |
| S1 | Story | Choose the vehicle when booking | E1 | | Yes |
| SP1 | Spike | Does the price change with the vehicle? | E1 | | Yes |
| S2 | Story | The operator sees which vehicle to service | E1 | S1 | Yes |
| S3 | Story | Change the vehicle of an appointment | E1 | S1, SP1 | No |
| S1.1 | Subtask | Access policy: only the owner can book for a vehicle | S1 | | Yes |
| S1.2 | Subtask | Selection rules with unit tests | S1 | | Yes |
| S1.3 | Subtask | Vehicle step in the booking screen | S1 | S1.2 | Yes |
| S1.4 | Subtask | QA run of AC1 to AC5 | S1 | S1.3 | Yes |

The `jira-publish` skill can create these once you approve them.
