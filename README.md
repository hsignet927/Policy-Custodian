# Policy-Custodian

Policy-Custodian is a comprehensive framework designed for simulating immutable policies, managing complex system states, and ensuring regulatory compliance through robust data analysis and verifiable system states. It provides a structured environment for defining, testing, and enforcing policies across a system.

## ✨ Features

*   **Immutable Policy Simulation:** Simulate and enforce policies in an immutable manner, ensuring that defined rules are consistent and tamper-proof.
*   **System State Management:** Provides components for meticulously tracking, managing, and updating the state of the system.
*   **Compliance Enforcement:** Tools for verifying system states against defined policies, ensuring ongoing regulatory compliance.
*   **Robust Data Analysis:** Implements analytical services to process state data, calculate metrics, and trace operational costs.
*   **Persistence Layer:** Integrated functionalities for managing and querying system states through specialized repository patterns (e.g., SQLite integration).
*   **Service Interaction:** Handles communication and protocol mapping, designed to manage complex system interactions (e.g., MCP handler).
*   **Testing Suite:** Includes extensive unit and integration testing to validate policy logic, state transitions, and compliance checks.
*   **Configurable Structure:** Supports layered configuration management via multiple TOML files for modular settings.

## 🛠️ Installation & Setup

Due to the structure, Policy-Custodian is designed as a framework to be deployed and configured.

### Prerequisites

*   Go Programming Language (Go 1.x recommended)

### Setup Steps

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/hsignet927/Policy-Custodian.git
    cd Policy-Custodian
    ```

2.  **Configuration:** Configure the framework using the provided configuration files.
    *   Review and update `config.toml`, `supabase_config.toml`, and `module_config.toml` to define system parameters, module settings, and external service details.

3.  **Build the Application:** Compile the Go application to create the necessary daemon or service binaries.
    ```bash
    go build .
    ```

4.  **Execution:** Deploy the compiled artifacts, often intended to run as background services (daemon mode).

## ⚙️ Core Functionality Overview

The framework is built around core Go modules that handle the operational logic:

**Policy Engine:**
The system leverages modules like `policy_simulator.go` and state management (`state.go`) to manage how policies are interpreted and applied, ensuring immutability throughout the state transitions.

**System Operations:**
Components like `daemon.go` and `cmd_logic.go` manage the execution lifecycle, handling external interactions via handlers (`mcp_handler.go`) and loading configuration.

**Data & Persistence:**
The framework supports persisted data through specialized repositories (`sqlite_device_repository.go`) and state trackers (`persistent_map.go`), allowing for high-integrity state recording required for compliance tracking.

**Compliance and Analysis:**
Dedicated modules, such as `serviceaccount_analyzer.go` and `compliance_test.go`, focus on analyzing system data outputs and verifying actual execution against the simulated or defined policies.

## 🧭 Repository Structure

The project is structured to separate configuration concerns from core operational logic and testing mechanisms:

*   **`src/`**: Contains the primary Go implementation files. This includes the policy logic, system states, data handlers, and compliance checks.
*   **`config.*`**: Holds external and module configurations (TOML files).
*   **`pyproject.toml`**: Manages Python dependencies used for ancillary data analysis or tooling.