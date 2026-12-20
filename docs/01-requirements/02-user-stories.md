# Functional Requirements: Roles & User Stories
**Project Name:** Appointment & Resource Booking Engine  
**Document Version:** 1.0  

## 1. Methodology
This document outlines the functional requirements of the system, captured as Agile User Stories. To ensure clarity and context, requirements are grouped by the specific system actor (Role). Each role is first defined by its primary objective and system needs, followed by the specific user stories required to fulfill those needs. 

Priorities are assigned as follows:
* **High:** Critical to the core functionality of the application. Must be implemented for the system to be viable.
* **Medium:** Important for a complete user experience, but the core flow can function without it in the initial release.
* **Low:** Nice-to-have features that enhance usability or provide minor administrative conveniences.

## 2. Patient Role
### 2.1 Role Description
* **Description:** The client or end-user seeking a service (e.g., a patient booking a medical consultation).
* **Primary Goal:** To find, book, and manage appointments conveniently and independently, without the friction of phone calls or administrative gatekeepers.
* **System Needs:** Browse available services, search for professionals by specialty, view real-time availability, securely book slots, and manage their own appointment history.

### 2.2 User Stories
| ID | Epic | User Story | Priority |
| :--- | :--- | :--- | :--- |
| **US-P-01** | Discovery | As a Patient, I want to view a paginated list of available Service Types so that I can understand the options, durations, and associated costs. | High |
| **US-P-02** | Discovery | As a Patient, I want to search for Professionals by specialty so that I can find a provider matching my specific needs. | High |
| **US-P-03** | Booking | As a Patient, I want to view the real-time availability of a selected Professional for a specific date so that I can choose a suitable time slot. | High |
| **US-P-04** | Booking | As a Patient, I want to securely book an available time slot so that my appointment is guaranteed and recorded in the system. | High |
| **US-P-05** | Management | As a Patient, I want to view a filtered list of my upcoming and past appointments so that I can track my schedule. | Medium |
| **US-P-06** | Management | As a Patient, I want to cancel my own upcoming appointment so that I can free up the slot for others if my plans change. | High |

## 3. Professional Role
### 3.1 Role Description
* **Description:** The individual providing the service (e.g., a doctor, therapist, or consultant).
* **Primary Goal:** To maintain an organized, up-to-date view of their daily schedule and manage their professional presence with minimal administrative overhead.
* **System Needs:** View daily/weekly schedules, update appointment statuses (e.g., mark as 'Completed' or 'No-Show'), and manage public-facing profile details (e.g., bio, hourly rate).

### 3.2 User Stories
| ID | Epic | User Story | Priority |
| :--- | :--- | :--- | :--- |
| **US-PR-01** | Schedule | As a Professional, I want to view my daily schedule of confirmed appointments so that I can prepare for my day. | High |
| **US-PR-02** | Schedule | As a Professional, I want to update the status of my appointments (e.g., to 'Completed' or 'No-Show') so that the system reflects the true outcome of the visit. | High |
| **US-PR-03** | Profile | As a Professional, I want to update my public profile information (e.g., bio, hourly rate) so that patients have accurate expectations. | Medium |

## 4. Administrator Role
### 4.1 Role Description
* **Description:** The clinic manager, owner, or operational staff member responsible for the overall health of the business.
* **Primary Goal:** To oversee clinic operations, configure system resources, and resolve edge cases or emergencies.
* **System Needs:** Full CRUD capabilities for Service Types and Professionals, global visibility into all appointments across the system, and the authority to override or modify any booking on behalf of other users.

### 4.2 User Stories
| ID | Epic | User Story | Priority |
| :--- | :--- | :--- | :--- |
| **US-A-01** | Configuration | As an Administrator, I want to create, update, and archive Service Types so that the clinic can adapt its offerings and pricing. | High |
| **US-A-02** | Configuration | As an Administrator, I want to onboard new Professionals into the system and assign them specialties so they can begin accepting bookings. | High |
| **US-A-03** | Oversight | As an Administrator, I want to view a globally filtered list of all appointments (by date, professional, or status) so that I can monitor clinic throughput. | Medium |
| **US-A-04** | Intervention | As an Administrator, I want to modify or cancel any appointment on behalf of a patient or professional so that I can handle emergencies or scheduling errors. | High |