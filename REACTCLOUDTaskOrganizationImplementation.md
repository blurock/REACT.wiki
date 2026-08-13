# Implementation Plan: Categorized Dashboard Reorganization for Data Exploration & Mechanism Creation

The goal of this refactoring is to reorganize the [`TaskDashboardComponent`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/task-dashboard/task-dashboard.component.ts) navigation sidebar into structured, expandable **Task Categories**. This separates existing **Data Inspection** tasks from upcoming **Mechanism Creation & Generation** tasks, providing a scalable architecture for adding future categories (e.g. Simulation, Kinetics, Thermo Estimation, DB Admin).

---

## Proposed Dashboard Organization & Categories

### Category 1: Data Inspection & Exploration (`explore`)
> **Icon**: `manage_search` | **Badge**: `EXPLORE`  
> **Description**: Inspect, query, and view catalog database objects, chemical structures, and thermodynamic data.

- **Molecules List** (`molecules` | icon: `science`)
- **Reaction Patterns** (`rxn-patterns` | icon: `schema`)
- **Sub-Structures** (`substructures` | icon: `grain`)
- **Benson Groups** (`benson-groups` | icon: `thermostat`)
- **Mechanisms List** (`mechanisms` | icon: `account_tree`)

---

### Category 2: Mechanism Creation & Data Generation (`create`)
> **Icon**: `auto_awesome` | **Badge**: `CREATE`  
> **Description**: Generate new chemical mechanisms, construct reaction pathways, and define custom species.

- **Mechanism Generator** (`generate-mechanism` | icon: `alt_route` | *New*)
  - Interactive wizard to generate complete reaction mechanisms from reactant species and specified elementary reaction rules.
- **Reaction Pattern Builder** (`build-rxn-pattern` | icon: `add_chart` | *New*)
  - Interactive tool to construct new reaction patterns and parameterize rate coefficients.
- **Molecule Creator & Editor** (`create-molecule` | icon: `add_circle` | *New*)
  - Draw new 2D chemical structures using Ketcher and register them in the REACT database.

---

### Category 3: Scalable Future Categories (Ready for Expansion)
> The new architecture makes it effortless to add future categories by defining new items in `TASK_CATEGORIES`:

- **Simulation & Kinetics** (`simulate` | icon: `insights`)
  - Ignition delay, flame speed calculation, and batch reactor simulation tasks.
- **Thermodynamic Analysis** (`thermo` | icon: `local_fire_department`)
  - NASA 7-coefficient polynomial fitting and Benson group additivity calculations.
- **Database Management** (`db-admin` | icon: `storage`)
  - Import/Export mechanisms, SDF files, and database backups.

---

## Architectural & Technical Changes

### 1. New Data Model: `TaskCategory`
**Location**: `src/app/models/task-category.models.ts`

```typescript
export interface CatalogTask {
  id: string;
  title: string;
  inpFile?: string;
  description: string;
  icon: string;
  type: 'catalog-view' | 'interactive-creator';
}

export interface TaskCategory {
  id: string;
  title: string;
  description: string;
  icon: string;
  badge: string;
  badgeColor: 'primary' | 'accent' | 'warn';
  isExpanded?: boolean;
  tasks: CatalogTask[];
}
```

---

### 2. Category Registry Service: `TaskCategoryRegistry`
**Location**: `src/app/services/task-category-registry.service.ts`

- Centralized registry providing structured task categories.
- Easily updated when new creation tasks or future categories are introduced.

---

### 3. Dashboard UI & Sidenav Redesign
**Location**: `src/app/components/task-dashboard/`

- **Grouped Sidenav Navigation**:
  - Render categories with distinct headers, category badges (`EXPLORE`, `CREATE`), icons, and task counts.
  - Expandable/collapsible accordion panels for each category.
- **Task Dispatcher**:
  - Displays standard `TaskListViewComponent` for `catalog-view` tasks.
  - Prepares placeholder container for interactive `interactive-creator` views (e.g. Mechanism Creation Wizard).

---

## Visual Dashboard Layout Mockup

```
┌───────────────────────────────────────────────────────────────────────────────┐
│ ⚛ REACTInterface Dashboard                     [ Edward Blurock ]  [ Sign Out ] │
├─────────────────────────┬─────────────────────────────────────────────────────┤
│  TASK CATEGORIES        │                                                     │
│                         │                                                     │
│ 🔍 EXPLORE DATA         │   Molecules List                                    │
│    Inspect & View       │   Retrieve catalog of molecules from REACT database  │
│  ├─ 🧪 Molecules List   │   ┌───────────────────────────────────────────────┐ │
│  ├─ ⑂ Rxn Patterns      │   │ [Catalog List Tab]   [Detail View Tab]       │ │
│  ├─ ⚛ Sub-Structures    │   │                                               │ │
│  ├─ 🌡 Benson Groups    │   │                                               │ │
│  └─ 🌳 Mechanisms List  │   └───────────────────────────────────────────────┘ │
│                         │                                                     │
│ ✨ CREATE & GENERATE    │                                                     │
│    Build & Generate     │                                                     │
│  ├─ 🔀 Mechanism Gen.   │                                                     │
│  ├─ ➕ Rxn Pattern Bldr │                                                     │
│  └─ ✏️ Molecule Creator  │                                                     │
└─────────────────────────┴─────────────────────────────────────────────────────┘
```

---

## Verification Plan

### Automated Tests
- Run `ng build` to verify clean compilation without TypeScript errors.

### Manual Verification
- Test navigating between Category 1 tasks (Molecules, Rxn Patterns, Substructures, Benson Groups, Mechanisms).
- Expand/collapse category sections in the left sidebar.
- Click Category 2 tasks (Mechanism Generator) to verify smooth task selection and title updating.
