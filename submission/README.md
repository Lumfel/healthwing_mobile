# HealthWing Mobile — Project Submission Deliverables

This folder contains the presentation video and written documentation for the **HealthWing Mobile** Android companion application (extending the existing PHP/MySQL HealthWing veterinary clinic web system).

## Deliverables

- **Video Presentation (1080p, 5m 27s):** [HealthWing_Presentation_Demo.mp4](./HealthWing_Presentation_Demo.mp4)
- **Project Documentation (PDF with Screenshots & Test Results):** [HealthWing_Project_Documentation.pdf](./HealthWing_Project_Documentation.pdf)
- **Android APK:** Upload `build/app/outputs/flutter-apk/app-debug.apk` to **GitHub Releases** (exceeds GitHub's 100 MB git object limit).

## Demo Test Accounts (`veterinarydb`, Password: `Password123!`)

| Role | Username | Display Name | PRC License |
|---|---|---|---|
| `owner` | `demo_owner` | Maria Clara Santos | N/A |
| `vet_staff` | `demo_vet` | Dr. Camille Reyes | `PRC-VET-004821` |
| `head_vet` | `demo_headvet` | Dr. Marco Bautista | `PRC-VET-001001` |
| `vet_staff` (`Pending`) | `demo_pendingvet` | Dr. Elena Cruz | `PRC-VET-009912` |

## Verification Summary
- `flutter analyze`: **0 issues**
- `flutter test`: **22 / 22 tests passed**
