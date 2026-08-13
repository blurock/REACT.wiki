# Implementation Plan: Dedicated Catalog Services with Shared Base Retrieval Method

The goal of this refactoring is to create a set of dedicated domain services for retrieving lists and item details for **Molecules**, **Reaction Patterns**, **Mechanisms**, **Benson Groups**, and **Sub-structures**. Each service will extend a common base method to encapsulate API calls.

---

## User Review Required

> [!NOTE]
> No UI or backend execution logic will change. All catalog lists and detail views will continue working seamlessly, but list retrieval will be encapsulated inside domain-specific Angular services.

---

## Proposed Architecture

### 1. `BaseCatalogService` (Common Method Parent Class)
**Location**: `src/app/services/catalog/base-catalog.service.ts`

Defines the common retrieval methods shared across all catalog services:
- `protected fetchCatalogList(taskId: string): Observable<CatalogItem[]>`
- `protected fetchItemDetails(taskId: string, itemName: string): Observable<string>`
- `public abstract getCatalogList(): Observable<CatalogItem[]>`
- `public abstract getItemDetails(itemName: string): Observable<string>`

---

### 2. Domain-Specific Catalog Services (`src/app/services/catalog/`)

#### A. `MoleculesService` (`src/app/services/catalog/molecules.service.ts`)
- `getCatalogList()` -> calls `this.fetchCatalogList('molecules')`
- `getItemDetails(name)` -> calls `this.fetchItemDetails('molecules', name)`

#### B. `RxnPatternsService` (`src/app/services/catalog/rxn-patterns.service.ts`)
- `getCatalogList()` -> calls `this.fetchCatalogList('rxn-patterns')`
- `getItemDetails(name)` -> calls `this.fetchItemDetails('rxn-patterns', name)`

#### C. `MechanismsService` (`src/app/services/catalog/mechanisms.service.ts`)
- `getCatalogList()` -> calls `this.fetchCatalogList('mechanisms')`
- `getItemDetails(name)` -> calls `this.fetchItemDetails('mechanisms', name)`

#### D. `BensonGroupsService` (`src/app/services/catalog/benson-groups.service.ts`)
- `getCatalogList()` -> calls `this.fetchCatalogList('benson-groups')`
- `getItemDetails(name)` -> calls `this.fetchItemDetails('benson-groups', name)`

#### E. `SubstructuresService` (`src/app/services/catalog/substructures.service.ts`)
- `getCatalogList()` -> calls `this.fetchCatalogList('substructures')`
- `getItemDetails(name)` -> calls `this.fetchItemDetails('substructures', name)`

---

### 3. `CatalogServiceRegistry` (Registry Dispatcher)
**Location**: `src/app/services/catalog/catalog-service-registry.service.ts`

- Injectable registry mapping `taskId` to its corresponding domain service (`MoleculesService`, `RxnPatternsService`, `MechanismsService`, `BensonGroupsService`, `SubstructuresService`).
- Exposes `getServiceForTask(taskId: string): BaseCatalogService`.

---

### 4. Component Refactoring: `TaskListViewComponent`
**Location**: `src/app/components/task-list-view/task-list-view.component.ts`

- Replace direct `ReactCloudApiService` catalog task calls with `CatalogServiceRegistry.getServiceForTask(this.task.id)`.
- `loadTaskData()` calls `service.getCatalogList()`.
- `onItemClick(item)` calls `service.getItemDetails(item.name)`.

---

## Service Hierarchy

```mermaid
graph TD
    A[TaskListViewComponent] --> B[CatalogServiceRegistry]
    
    B --> |taskId: 'molecules'| C[MoleculesService]
    B --> |taskId: 'rxn-patterns'| D[RxnPatternsService]
    B --> |taskId: 'mechanisms'| E[MechanismsService]
    B --> |taskId: 'benson-groups'| F[BensonGroupsService]
    B --> |taskId: 'substructures'| G[SubstructuresService]
    
    C --> |extends / calls common method| H[BaseCatalogService]
    D --> |extends / calls common method| H
    E --> |extends / calls common method| H
    F --> |extends / calls common method| H
    G --> |extends / calls common method| H
    
    H --> I[ReactCloudApiService]
```

---

## Verification Plan

### Automated Tests
- Run `ng build` to verify clean TypeScript compilation.

### Manual Verification
- Test all 5 task views in the browser (http://localhost:4200):
  1. Molecules List (`butane`, `oxygen`)
  2. Reaction Patterns (`AlkoxyDecomp`)
  3. Mechanisms List (`butane-AlkoxyDecomp`)
  4. Benson Groups (`CH3`)
  5. Sub-Structures
- Verify item list loading and item detail rendering for each task view.
