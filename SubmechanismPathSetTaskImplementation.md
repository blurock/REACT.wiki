# Implementation Plan - Submechanism Path Set Task

Add a new task, **'Submechanism Path Set'**, to `REACTInterface`. This task enables users to select a molecule, manage a list of pathway root files (`.lsr`), batch-generate submechanisms for the molecule across all selected paths, and view the results via a pull-down selection menu.

## User Review Required

> [!NOTE]
> The initial set of 9 pathway root files is pre-configured as specified:
> `BetaHPeroxyToOlefin`, `AlkoxyFromPeroxy`, `BasicLowTemperatureV3`, `OlefinCarbonylFromPeroxy`, `AlkeneFromRadical`, `CyclicEtherFromQOOH`, `ROOHFromPeroxylRadical`, `PeroxyFromHydrogenPeroxide`, `AlphaHHydroPeroxylIsomerization`.
> Users can freely add new paths from available `.lsr` files or remove existing ones prior to batch generation.

## Proposed Changes

### REACTInterface Frontend

#### [MODIFY] [task-category.models.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/models/task-category.models.ts)
- Extend `CatalogTask.type` type definition to include `'submechanism-path-set'`.

#### [MODIFY] [task-category-registry.service.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/task-category-registry.service.ts)
- Register the `'Submechanism Path Set'` task under the **Create & Generate** category with `type: 'submechanism-path-set'`, description, and icon (`alt_route` / `account_tree`).

#### [NEW] [submechanism-path-set.component.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/submechanism-path-set/submechanism-path-set.component.ts)
- Component logic handling:
  - **Molecule selection**: Autocomplete from database catalog (`MoleculesService`), validation badges, supplementary species input.
  - **Path Set management**: Initialized with array of the 9 required default path names.
  - **Add/Remove Path actions**: Methods `addPath(pathName)`, `removePath(pathName)`, `resetDefaultPaths()`, `clearAllPaths()`. Autocomplete for adding paths loaded from `ReactCloudApiService.getSubmechanismPaths()`.
  - **Batch execution**: Sequential or batch invocation of `apiService.runSubmechanismFromPath(...)` for each selected path, tracking progress per path.
  - **Pull-down mechanism viewer**: Populates a created submechanisms array (`{ mechName, pathName, exitCode, output, details, sections }`). Drops down a `mat-select` control to pick a created submechanism and view its full Benson/Reaction/Structure cards and raw execution log.

#### [NEW] [submechanism-path-set.component.html](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/submechanism-path-set/submechanism-path-set.component.html)
- Template layout containing:
  - Header banner describing the task.
  - Two primary input panels:
    1. **Molecule Selection Panel**: Input field with autocomplete + supplementary species.
    2. **Submechanism Path Set Panel**: Active path chips/cards with remove (`X`) buttons, path count badge, add path input with autocomplete, "Add Path" button, and "Reset Defaults" button.
  - Execution card with progress bar showing batch progress (e.g. `Generating 3 of 9: propane-AlkeneFromRadical...`).
  - **Results Workspace**:
    - Pull-down dropdown (`mat-select`) listing all created submechanisms (e.g. `propane-BetaHPeroxyToOlefin`, `propane-AlkoxyFromPeroxy`, etc.).
    - Interactive viewer using `app-benson-group-detail` and raw log output for the submechanism selected in the pull-down list.

#### [NEW] [submechanism-path-set.component.scss](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/submechanism-path-set/submechanism-path-set.component.scss)
- Modern theme styles consistent with `SubmechanismCreatorComponent` and `REACTInterface` design guidelines.

#### [MODIFY] [task-dashboard.component.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/task-dashboard/task-dashboard.component.ts)
- Import `SubmechanismPathSetComponent` and declare it in standalone imports array.

#### [MODIFY] [task-dashboard.component.html](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/task-dashboard/task-dashboard.component.html)
- Add `<ng-container *ngIf="selectedTask.type === 'submechanism-path-set'">` dispatcher rendering `<app-submechanism-path-set></app-submechanism-path-set>`.

---

## Verification Plan

### Automated Build Verification
- Execute `npm run build` inside `REACTInterface` to ensure clean Angular compilation with no TypeScript or template errors.

### Manual UI Verification
1. Launch `REACTInterface` app.
2. Navigate to **Create & Generate** -> **Submechanism Path Set**.
3. Verify molecule selection panel works with autocomplete and database catalog validation.
4. Verify initial path set contains the 9 paths:
   - `BetaHPeroxyToOlefin`, `AlkoxyFromPeroxy`, `BasicLowTemperatureV3`, `OlefinCarbonylFromPeroxy`, `AlkeneFromRadical`, `CyclicEtherFromQOOH`, `ROOHFromPeroxylRadical`, `PeroxyFromHydrogenPeroxide`, `AlphaHHydroPeroxylIsomerization`.
5. Test removing a path from the list (taking away).
6. Test adding a path from the autocomplete input.
7. Click "Create All Submechanisms" and observe batch generation progress.
8. Verify the pull-down list (dropdown) contains all generated submechanisms.
9. Select different items from the pull-down list and verify the mechanism details, reactions, thermodynamics, structures, and raw logs update accordingly.
