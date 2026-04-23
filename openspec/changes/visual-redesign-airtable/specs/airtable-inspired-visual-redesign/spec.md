## ADDED Requirements

### Requirement: Airtable-inspired shell
The application SHALL render the Todo List inside a white, low-noise canvas with deep navy text, Airtable Blue accents, and subtle blue-tinted depth consistent with the reference design language.

#### Scenario: Default page styling
- **WHEN** the page loads with no user interaction
- **THEN** the background, text color, and container treatment SHALL visually match the Airtable-inspired system rather than a generic browser default

### Requirement: Branded heading
The application SHALL display the main heading as TaskGrid and present it using the documented display-oriented typography treatment.

#### Scenario: Heading visibility
- **WHEN** the main title is rendered
- **THEN** it SHALL read TaskGrid and appear as the strongest typographic element on the page

### Requirement: Clean input field
The application SHALL style the task input as a restrained system field with clear boundaries, comfortable spacing, and a focus treatment that fits the overall visual language.

#### Scenario: Input focus
- **WHEN** the user focuses the input
- **THEN** the field SHALL remain legible, clearly bounded, and visually consistent with the rest of the form controls

### Requirement: Primary add button
The application SHALL style the add button as the primary action using Airtable Blue, white text, and the documented button proportions and radius.

#### Scenario: Add action emphasis
- **WHEN** the add button is displayed beside the input
- **THEN** it SHALL read as the page’s primary action without overpowering the rest of the interface

### Requirement: List item presentation
The application SHALL present each todo item as a calm, clearly separated list row or card with the documented spacing, border, and depth treatment.

#### Scenario: Multiple items on screen
- **WHEN** several tasks are listed
- **THEN** each item SHALL remain easy to scan and visually separated from neighboring items

### Requirement: Checkbox styling
The application SHALL render checkboxes as restrained system controls with clear checked and unchecked states that match the overall brand tone.

#### Scenario: Task completion toggle
- **WHEN** a user views or toggles a checkbox
- **THEN** the checked and unchecked states SHALL be immediately distinguishable without introducing decorative styling

### Requirement: Destructive delete button
The application SHALL style the delete action as a secondary destructive control that is visually quieter than the primary action while still clearly indicating risk.

#### Scenario: Item removal control
- **WHEN** the delete button is shown for a task
- **THEN** it SHALL be identifiable as a destructive action without drawing more attention than the add button

### Requirement: Completion summary
The application SHALL display the completion summary as small, legible, low-emphasis text that reports the completed count in the form X / Y 已完成.

#### Scenario: Summary update
- **WHEN** the number of completed tasks changes
- **THEN** the summary SHALL update to reflect the current count while remaining visually subordinate to the list

### Requirement: Empty state
The application SHALL show an empty state with generous whitespace, calm typography, and minimal visual noise when there are no todos.

#### Scenario: No tasks available
- **WHEN** the list contains no items
- **THEN** the empty state SHALL appear instead of the task list and match the same restrained Airtable-inspired tone
