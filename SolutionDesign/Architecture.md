# MES/ERP Solution Architecture for Smart Manufacturing

**Author:** Tran Duc An  
**Version:** 1.0  
**Architecture Type:** Open-Source Smart Manufacturing Platform  
**Reference Framework:** ISA-95 / Industry 4.0 / MOM (Manufacturing Operations Management)

---

# Executive Summary

This document describes a complete Manufacturing Execution System (MES) and Enterprise Resource Planning (ERP) solution architecture built using open-source technologies.

The architecture follows a layered industrial model that integrates shop-floor equipment, industrial data collection, manufacturing operations, and enterprise management into a unified platform.

The solution combines:

- FUXA SCADA/HMI
- InfluxDB Historian
- Grafana Analytics
- Node-RED Integration Platform
- MQTT Event Bus
- ERPNext MES & ERP

The architecture is designed to provide:

- Real-time manufacturing visibility
- Production traceability
- Quality management
- Maintenance management
- Inventory management
- Enterprise planning
- AI-ready integration

---

# Architecture Principles

## 1. Open Source First

Avoid vendor lock-in and reduce licensing costs.

## 2. Event-Driven Design

Use MQTT for asynchronous communication and scalability.

## 3. Cloud-Native Deployment

Deploy using Docker and Kubernetes.

## 4. Modular Architecture

Each layer can evolve independently.

## 5. Standards-Based Integration

Use:

- OPC-UA
- MQTT
- REST API
- WebSocket

---

# Manufacturing Architecture Layers

## Layer 0 — Physical Devices

### Components

- Sensors
- Actuators
- Robots
- Production Machines
- Siemens S7 PLCs

### Responsibilities

- Execute physical processes
- Generate real-time operational data

### Output Data

- Machine State
- Production Count
- Temperature
- Pressure
- Alarm Status
- Energy Consumption

---

## Layer 1 — SCADA/HMI

### Technology

FUXA

### Functions

- HMI Screens
- Alarm Management
- Event Monitoring
- PLC Connectivity
- Operator Visualization

### Supported Protocols

- Siemens S7
- Modbus TCP
- OPC-UA
- MQTT

### Responsibilities

- Read PLC tags
- Display operator dashboards
- Manage alarms
- Forward process data

---

## Layer 2 — Data Acquisition & Integration

### Components

### InfluxDB

Industrial historian for:

- Production counts
- Temperatures
- Pressures
- OEE metrics
- Machine events

### Grafana

Visualization platform for:

- OEE dashboards
- SPC dashboards
- Maintenance dashboards
- Energy monitoring

### Node-RED

Integration engine responsible for:

- Data transformation
- Workflow orchestration
- API integration
- Event processing

### MQTT

Enterprise event bus supporting:

- Machine events
- Production events
- Alarm events
- Quality events

### Responsibilities

- Data collection
- Data transformation
- Event distribution
- System integration

---

## Layer 3 — MES

### Platform

ERPNext Manufacturing

### Core Functions

#### Production Planning

- Production Orders
- Work Orders
- Routing
- BOM Management

#### Shop Floor Control

- Production Tracking
- WIP Monitoring
- Labor Reporting

#### Quality Management

- Inspection Plans
- Quality Checks
- Non Conformance Management

#### Traceability

- Batch Tracking
- Lot Tracking
- Product Genealogy

#### Maintenance

- Preventive Maintenance
- Corrective Maintenance
- Asset Management

### Responsibilities

- Manufacturing execution
- Production monitoring
- Quality control
- Resource coordination

---

## Layer 4 — ERP

### Platform

ERPNext ERP

### Modules

#### Sales

- CRM
- Quotations
- Sales Orders

#### Procurement

- Supplier Management
- RFQ
- Purchase Orders

#### Inventory

- Multi Warehouse
- Stock Management
- Material Planning

#### Finance

- Accounts Receivable
- Accounts Payable
- General Ledger
- Cost Accounting

#### Human Resources

- Employee Management
- Payroll
- Attendance

### Responsibilities

- Enterprise planning
- Financial management
- Supply chain management

---

# Enterprise Architecture Overview

```mermaid
flowchart TB

    subgraph L0["Layer 0 - Physical Devices"]
        PLC[Siemens S7 PLC]
        Sensor[Sensors]
        Robot[Robots]
        Machine[Machines]
    end

    subgraph L1["Layer 1 - SCADA/HMI"]
        FUXA[FUXA]
    end

    subgraph L2["Layer 2 - Data Platform"]
        MQTT[MQTT]
        NODERED[Node-RED]
        INFLUX[InfluxDB]
        GRAFANA[Grafana]
    end

    subgraph L3["Layer 3 - MES"]
        ERP_MFG[ERPNext Manufacturing]
        OEE[OEE Engine]
        TRACE[Traceability]
        QUALITY[Quality]
        CMMS[Maintenance]
    end

    subgraph L4["Layer 4 - ERP"]
        SALES[Sales]
        PURCHASE[Purchasing]
        INVENTORY[Inventory]
        FINANCE[Finance]
        HR[Human Resources]
    end

    PLC --> FUXA
    Sensor --> FUXA
    Robot --> FUXA
    Machine --> FUXA

    FUXA --> MQTT
    FUXA --> INFLUX

    MQTT --> NODERED

    NODERED --> ERP_MFG

    ERP_MFG --> OEE
    ERP_MFG --> TRACE
    ERP_MFG --> QUALITY
    ERP_MFG --> CMMS

    INFLUX --> GRAFANA

    ERP_MFG --> SALES
    ERP_MFG --> PURCHASE
    ERP_MFG --> INVENTORY
    ERP_MFG --> FINANCE
    ERP_MFG --> HR
```

---

# End-to-End Data Flow

## Production Planning

ERPNext generates:

- Production Orders
- Work Orders
- Material Requirements

## Execution

Operators execute orders through:

- ERPNext Manufacturing
- FUXA HMI

## Data Collection

PLC data is collected by FUXA.

## Historian Storage

Production data is stored in InfluxDB.

## Integration

Node-RED processes machine events and business transactions.

## MES Updates

Production results are synchronized to ERPNext.

## ERP Updates

ERP processes:

- Inventory movements
- Cost calculations
- Purchasing requirements

## Analytics

Grafana displays:

- OEE
- Quality KPIs
- Downtime Analysis
- Production Metrics

---

# OEE Architecture

```mermaid
flowchart LR

    Machine --> PLC
    PLC --> FUXA

    FUXA --> InfluxDB

    InfluxDB --> OEE

    OEE --> Grafana

    OEE --> ERPNext
```

### OEE Metrics

Availability

```text
Run Time / Planned Time
```

Performance

```text
Actual Output / Ideal Output
```

Quality

```text
Good Parts / Total Parts
```

OEE

```text
Availability × Performance × Quality
```

---

# AI Extension Architecture

## AI Manufacturing Copilot

Capabilities:

- SOP Assistant
- Troubleshooting Assistant
- Knowledge Search
- Root Cause Analysis

## Predictive Maintenance

AI models predict:

- Machine failures
- Asset degradation
- Maintenance windows

## Production Optimization

AI can recommend:

- Production schedules
- Resource allocation
- Inventory optimization

---

# Technology Stack

| Layer | Technology |
|---------|---------|
| ERP | ERPNext |
| MES | ERPNext Manufacturing |
| SCADA | FUXA |
| Historian | InfluxDB |
| Dashboard | Grafana |
| Integration | Node-RED |
| Event Bus | MQTT |
| Database | MariaDB/PostgreSQL |
| Caching | Redis |
| Container Platform | Docker |
| Orchestration | Kubernetes |
| CI/CD | GitHub Actions |
| AI Platform | Claude + OpenAI |

---

# Non-Functional Requirements

## Availability

99.9%

## Scalability

- Multi Production Line
- Multi Factory
- Multi Region

## Security

- SSO
- OAuth2
- RBAC
- Audit Logs

## Disaster Recovery

- Database Backup
- Historian Backup
- Configuration Backup

---

# Future Roadmap

## Phase 1

Core ERP + Manufacturing

## Phase 2

SCADA Integration

## Phase 3

OEE & Traceability

## Phase 4

AI Copilot

## Phase 5

Predictive Analytics

## Phase 6

Multi-Factory Deployment

---

# Conclusion

This architecture provides a complete open-source manufacturing platform covering:

- Shop Floor Automation
- Industrial Data Collection
- Manufacturing Execution
- Enterprise Planning
- Analytics
- AI Enablement

By combining FUXA, InfluxDB, Grafana, Node-RED, MQTT, and ERPNext, organizations can build a scalable and future-proof digital manufacturing ecosystem capable of supporting Industry 4.0 initiatives while maintaining full ownership of their technology stack.