# Triotech Design System (Figma-Ready)

This document serves as the official mapping for handoff between Figma and Code. All styles, components, and layout rules are mirrored in the project's CSS variables.

## 🧩 Figma Page Structure
- **01 – Foundations**: Color styles, Typography, Spacing, Grids.
- **02 – Components**: Buttons, Cards, Inputs, Nav, Modals.
- **03 – Layouts**: Grid systems, Section padding, Containers.
- **04 – Diagrams**: Architecture mapping, Data flow color system.
- **05 – Marketing / 3D**: Hero visuals, Abstract 3D assets, Brand showcasing.

---

## 🎨 Foundations (Figma Styles)

### Color Styles
| Style Name | Hex | CSS Variable |
| :--- | :--- | :--- |
| **Brand / Primary** | `#1F4FD8` | `--color-accent-primary` |
| **Brand / Secondary** | `#06B6D4` | `--color-accent-secondary` |
| **Background / Default** | `#F8FAFC` | `--color-bg-primary` |
| **Surface / Card** | `#FFFFFF` | `--color-bg-card` |
| **Border / Default** | `#E5E7EB` | `--color-border` |
| **Text / Primary** | `#0F172A` | `--color-text-primary` |
| **Text / Secondary** | `#475569` | `--color-text-secondary` |
| **Text / Muted** | `#64748B` | `--color-text-tertiary` |
| **Status / Success** | `#22C55E` | `--color-success` |
| **Status / Warning** | `#F59E0B` | `--color-warning` |
| **Status / Error** | `#EF4444` | `--color-error` |

### Typography Styles
| Style Name | Size (px) | Weight | Usage |
| :--- | :--- | :--- | :--- |
| **Text / H1** | 48 | Semibold | Page hero |
| **Text / H2** | 36 | Semibold | Section headers |
| **Text / H3** | 24 | Medium | Cards |
| **Text / Body** | 16 | Regular | Main content |
| **Text / Small** | 14 | Regular | Labels, meta |

---

## 🧱 Core Components (Auto Layout)

### 🔘 Button
- **Component**: `Button / Primary`
- **Padding**: `16 × 24`
- **Radius**: `12px`
- **Fill**: `Brand / Primary`
- **Variants**: Primary, Secondary (Outline), Ghost.

### 🧱 Card
- **Component**: `Card / Default`
- **Background**: `Surface / Card`
- **Radius**: `16px`
- **Padding**: `24px`
- **Border**: `Border / Default`
- **Shadow**: Subtle (`Y:4, blur:12, 10% black`)
- **Variants**: Service Card, Solution Card, Use Case Card.

### 🧭 Navigation
- **Component**: `Navbar / Desktop`
- **Height**: `72px`
- **BG**: `White (Light) / Transparent (Dark overlay)`
- **Active item**: Primary blue underline.
- **Mega menu**: Cards + Icons layout.

---

## 🏗 Architecture Diagram Color System

(For cloud, security & enterprise diagrams)

| Layer | Color | Hex |
| :--- | :--- | :--- |
| **User / Client** | Light Blue | `#DBEAFE` |
| **Application Layer**| Primary Blue | `#1F4FD8` |
| **Services** | Teal | `#06B6D4` |
| **Data Layer** | Indigo | `#312E81` |
| **AI / Automation** | Green | `#10B981` |
| **Security Boundary**| Red outline | `#EF4444` |
| **Infrastructure** | Slate | `#334155` |

### Diagram Rules
1. **Rounded Rectangles**: Radius `8–12px`.
2. **Solid Arrows**: No dotted arrows unless representing asynchronous operations.
3. **Security Boundaries**: Dashed red stroke (`#EF4444`).
4. **No Gradients**: Solid fills only for maximum clarity in documentation.

---

## 🧊 3D Elements & Web Design Showcasing

### 🧊 Style Direction
- **Soft lighting, matte surfaces, rounded geometry.**
- **Neutral backgrounds** with **Brand blue highlights**.
- **Avoid**: Glassmorphism overload, neon glows, heavy animations.

### 🎯 Implementation
- **Spline**: Used for interactive hero elements and subtle background nodes.
- **Fallbacks**: Static images for users with low-power devices.
- **Performance**: High-intensity 3D should only load after first meaningful paint.
