# Conversation Flow – SmileCare Dental Clinic

```mermaid
flowchart TD

A[Customer sends "Hi"] --> B[Greeting]

B --> C[Ask Customer Intent]

C --> D{Customer Choice}

D -->|Book Appointment| E[Choose Service]

D -->|View Services| F[Display Dental Services]

D -->|Talk to Receptionist| G[Human Handoff]

E --> H[Ask Preferred Date]

H --> I[Show Available Time Slots]

I --> J[Customer Selects Slot]

J --> K[Appointment Confirmation]

K --> L[Booking Successful]

L --> M[Reminder / Follow-up]

M --> N[Conversation Ends]
```