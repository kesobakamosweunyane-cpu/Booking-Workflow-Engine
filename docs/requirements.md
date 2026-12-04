# Booking Workflow Engine — Requirements

## 1. Project Overview

The Booking Workflow Engine is a backend application that manages booking requests, approval processes, booking status changes, and audit history.

The system will use Java, Spring Boot, and MySQL.

## 2. Booking Statuses

Every booking must have one of the following statuses:

- `DRAFT` — Booking has been created but not submitted.
- `PENDING_APPROVAL` — Booking is waiting for a manager's decision.
- `APPROVED` — Booking has been approved.
- `REJECTED` — Booking has been rejected.
- `CANCELLED` — Booking has been cancelled.
- `COMPLETED` — Booking has been completed.

## 3. Allowed Status Transitions

| Current Status | Action | New Status |
|---|---|---|
| DRAFT | Submit | PENDING_APPROVAL |
| PENDING_APPROVAL | Approve | APPROVED |
| PENDING_APPROVAL | Reject | REJECTED |
| PENDING_APPROVAL | Cancel | CANCELLED |
| APPROVED | Cancel | CANCELLED |
| APPROVED | Complete | COMPLETED |

Rejected, cancelled, and completed bookings cannot be changed to another status.

## 4. Business Rules

1. A booking must have a valid start date and end date.
2. The end date must be after the start date.
3. Required booking information cannot be empty.
4. Only managers can approve or reject bookings.
5. Users can cancel their own bookings at least two hours before the booking starts.
6. The system must prevent overlapping pending or approved bookings for the same resource.
7. A booking can only move through the allowed status transitions.
8. Every status change must be recorded in the audit log.

## 5. User Roles

The system will have two roles:

- `USER` — Can create bookings, view their bookings, submit requests, and cancel their own eligible bookings.
- `MANAGER` — Can view booking requests and approve or reject them.

## 6. Booking Information

Each booking will contain:

- Booking ID
- Requester ID
- Resource ID
- Start date and time
- End date and time
- Current status
- Booking reason
- Date created

## 7. Audit Log

Every booking status change must create an audit record containing:

- Booking ID
- Previous status
- New status
- User responsible for the change
- Date and time of the change
- Reason for the change, where applicable

Audit records must be retained as booking history.

## 8. Project Goals

The application should demonstrate:

- Java programming
- Spring Boot
- REST API development
- MySQL database integration
- Business rule validation
- Role-based permissions
- Booking status management
- Audit logging
- Automated testing