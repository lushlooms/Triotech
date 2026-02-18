# Triotech Technical Architecture

This document describes the architectural standards and patterns for Triotech's enterprise solutions.

## 🎨 Diagram Legend

Architecture diagrams for sales decks and technical docs must follow this color palette:

| Layer | Color | Hex | Usage |
| :--- | :--- | :--- | :--- |
| **User / Client** | Blue (Light) | `#DBEAFE` | External users, browsers, mobile devices |
| **Application** | Blue (Dark) | `#1F4FD8` | Web servers, Load balancers, Front-end |
| **Services** | Teal | `#06B6D4` | APIs, Microservices, Business logic |
| **Data** | Indigo | `#312E81` | Databases, Storage, Caching |
| **AI / Automation**| Green | `#10B981` | ML Models, RPA bots, Data pipelines |
| **Security** | Red | `#EF4444` | Firewalls, IDP, Encryption boundaries |
| **Infrastructure** | Slate | `#334155` | VPCs, Kubernetes nodes, Virtual hardware |

---

## 🏗 Standard Models

### 1. Cloud Architecture (Multi-Region)
- **Primary Blue Layer**: Public-facing load balancers.
- **Teal Layer**: Containerized application logic.
- **Indigo Layer**: Global managed database instances.
- **Red Boundary**: VPC flow logs and Zero Trust authentication.

### 2. Zero Trust Security Model
- **Dashed Red Boundary** around ALL assets.
- Identity-based access (Application Layer) before reaching internal Services.
- Continuous monitoring (Infrastructure Layer).

### 3. AI Data Pipeline
- **Indigo (Source)** → **Green (Processing)** → **Teal (API)** → **User**.
- Green layer represents specialized compute for inference and training.

---

## 🧭 Diagram Rules
- **Radius**: All boxes should use `12px` corner radius.
- **Stroke**: Clear, solid strokes for connectivity.
- **Connectors**: Use solid arrows for synchronous flows; dashed arrows for async/event-driven.
- **Security Boundaries**: Always a dashed red stroke.
- **Labels**: Dark charcoal text on light backgrounds for readability.
