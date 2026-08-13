# Walkthrough: Dedicated Domain Catalog Services Refactoring

The goal of this refactoring was to introduce a set of dedicated domain services for retrieving catalog lists and item details (**Molecules**, **Reaction Patterns**, **Mechanisms**, **Benson Groups**, and **Sub-structures**), with all services inheriting from a common base class.

---

## Service Architecture Implemented

### 1. `BaseCatalogService` ([base-catalog.service.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/catalog/base-catalog.service.ts))
Abstract parent service defining common API retrieval methods:
- `protected fetchCatalogList(taskId, rootName)` -> delegates list execution to `ReactCloudApiService`
- `protected fetchItemDetails(taskId, itemName, rootName)` -> delegates detail retrieval to `ReactCloudApiService`
- `public abstract getCatalogList(rootName)`
- `public abstract getItemDetails(itemName, rootName)`

### 2. Domain-Specific Services (`src/app/services/catalog/`)
- **`MoleculesService`** ([molecules.service.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/catalog/molecules.service.ts)): Encapsulates `molecules` catalog retrieval.
- **`RxnPatternsService`** ([rxn-patterns.service.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/catalog/rxn-patterns.service.ts)): Encapsulates `rxn-patterns` catalog retrieval.
- **`MechanismsService`** ([mechanisms.service.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/catalog/mechanisms.service.ts)): Encapsulates `mechanisms` catalog retrieval.
- **`BensonGroupsService`** ([benson-groups.service.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/catalog/benson-groups.service.ts)): Encapsulates `benson-groups` catalog retrieval.
- **`SubstructuresService`** ([substructures.service.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/catalog/substructures.service.ts)): Encapsulates `substructures` catalog retrieval.

### 3. `CatalogServiceRegistry` ([catalog-service-registry.service.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/catalog/catalog-service-registry.service.ts))
Registry mapping `taskId` to its respective domain service instance (`getServiceForTask(taskId)`).

### 4. `TaskListViewComponent` Refactoring ([task-list-view.component.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/task-list-view/task-list-view.component.ts#L130-L170))
Updated `loadTaskData()` and `onItemClick()` to delegate catalog list fetching and item detail loading directly to `CatalogServiceRegistry.getServiceForTask(this.task.id)`.

---


- **Live Endpoint**: Verified and running on [http://localhost:4200](http://localhost:4200).
