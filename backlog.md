# Campus Barter System - Agile Backlog

## Project Overview
The Campus Barter System is a full-stack web application designed for university students to trade essentials (textbooks, electronics, furniture) safely without cash transactions.

---

## Sprint 1: Core Foundation (29 Story Points)
**Milestone:** `Sprint 1 - Minimum Viable Product`

### 1. Student Registration & ID Verification
- **User Story:** As a **Student**, I need to **register using my University ID** so that **the platform remains exclusive and safe for students**.
- **Acceptance Criteria:**
  - **Given** I am a new visitor on the sign-up page
  - **When** I enter my university email and upload my student ID photo
  - **Then** the system creates a pending account for admin verification
- **Label:** `Sprint Backlog`, `High Priority`
- **Estimation:** 8 Points
- **Status:** Done

### 2. Item Listing with Categories
- **User Story:** As a **Student**, I need to **list my textbooks and electronics with categories** so that **other students can easily find them**.
- **Acceptance Criteria:**
  - **Given** I am logged into my student account
  - **When** I fill out the "List Item" form with a photo, description, and category
  - **Then** my item appears in the marketplace gallery
- **Label:** `Sprint Backlog`, `High Priority`
- **Estimation:** 7 Points
- **Status:** Done

### 3. Advanced Search & Filtering
- **User Story:** As a **Student**, I need to **search for items by category and condition** so that **I can quickly find the textbooks I need for class**.
- **Acceptance Criteria:**
  - **Given** I am on the marketplace home page
  - **When** I enter a keyword and select a specific category (e.g., Electronics)
  - **Then** the system displays only relevant non-expired listings
- **Label:** `Sprint Backlog`, `Medium Priority`
- **Estimation:** 4 Points
- **Status:** Review/QA

### 4. Trade Proposal System
- **User Story:** As a **Student**, I need to **propose a trade for an item I want** so that **I can exchange my items without using money**.
- **Acceptance Criteria:**
  - **Given** I am viewing an item listed by another student
  - **When** I click "Propose Trade" and select one of my own items to offer
  - **Then** the owner receives a notification and can accept/decline
- **Label:** `Sprint Backlog`, `High Priority`
- **Estimation:** 8 Points
- **Status:** In Progress
- **Assignee:** @USER

---

## Technical Debt (Requirements 9 & 10)
**Label:** `technical debt`

### 5. Search Engine Optimization (Technical Debt)
- **User Story:** As a **Developer**, I need to **migrate from basic SQL search to Elasticsearch** so that **search performance remains fast as the user base grows**.
- **Estimation:** 5 Points
- **Label:** `technical debt`, `Sprint 2 Backlog`

### 6. Admin Fraud Detection (Technical Debt)
- **User Story:** As an **Administrator**, I need to **implement automated ML image analysis for fraud detection** so that **I don't have to manually moderate 100% of listings**.
- **Estimation:** 8 Points
- **Label:** `technical debt`, `Sprint 2 Backlog`

---

## Product Backlog (Future Sprints)
- [ ] Real-time Chat messaging between traders (8 pts)
- [ ] Location-based matching (Campus Zones) (5 pts)
- [ ] Mobile PWA Support (8 pts)
- [ ] Payment fallback for unequal trades (13 pts)
