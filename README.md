# secure-custodian

A system for managing remote agents, ensuring device integrity via Trusted Platform Modules (TPM), and facilitating secure file routing and management across a distributed system.

## ✨ Features

**Remote Agent Management**
Manages and interacts with numerous remote agents, providing a unified interface for orchestration and state monitoring.

**Device Integrity via TPM**
Utilizes TPM chip measurements to ensure the cryptographic integrity and verifiable health of remote devices, preventing tampering and ensuring secure operation.

**Secure File Routing**
Implements mechanisms for securely routing files between agents and locations, ensuring data is handled with high security.

**Hardware and Process Monitoring**
Provides deep inspection capabilities on running processes, system call operations, and general cluster overview, aiding in anomaly detection and compliance.

**System and Agent Monitoring**
Handles communication through a hub system (network and provider integration) to continuously monitor agent status, run authorized actions, and perform data synchronization.

## 🚀 Setup Instructions

This repository contains the source code and command-line tools for the Secure Custodian system.

### Prerequisites

*   Go runtime environment
*   Necessary system dependencies for hardware (e.g., access to TPM services, system tooling).

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/brzdev6969/secure-custodian.git
    cd secure-custodian
    ```

2.  **Build the application:**
    (Specific build command will depend on `src/cmd.go` implementation.)
    ```bash
    go build ./cmd
    ```

3.  **Configuration:**
    System configuration settings are managed via `settings.json`. Ensure proper configuration before running any remote operations.

## ⚙️ Architecture Highlights

The system is organized into core modules focusing on security primitives, networking, data persistence, and operational checks.

*   **Core Logic (`src/core`):** Contains the foundational structures for authentication, process handling, file formatting, authorization logic, cluster overviews, and drift action policies.
*   **Network Agents (`src/network`):** Manages connectivity to remote agents and integrates with external providers, providing the backbone for remote control.
*   **Data Persistence (`src/db`):** Uses an SQLite repository (`sqlite_device_repository.go`) for storing critical device and agent states.

## 📚 Documentation & Reference

Detailed internal documentation, command structure, and configuration parameters are defined within the source files. Refer to `api_definition.json` and the build output for runtime specifications.