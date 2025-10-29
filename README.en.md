# ToDoCombine

A small demo "To-Do List" app built with SwiftUI using Combine and the MVVM architecture.

[Русская версия](README.md)

## Features
- **Add/Edit/Delete** tasks
- **Form validation** for creating/editing a task
- **Local data persistence** via `UserDefaults` (with `FileManager` helper)
- **Reactive UI updates** using `Combine` and `@EnvironmentObject`

## Tech Stack
- **SwiftUI** — UI
- **Combine** — reactive state management
- **MVVM** — separation of concerns
- **UserDefaults/FileManager** — local storage

## Requirements
- Xcode 14+ (recommended)
- iOS 15+ (adjust in target settings if needed)

## How to Run
1. Open `ToDoCombine.xcodeproj` in Xcode.
2. Select an iOS simulator or a connected device.
3. Press ▶︎ Run.

## Project Structure
```
ToDoCombine/
├─ ToDoCombineApp.swift        // SwiftUI entry point
├─ Info.plist
├─ Assets.xcassets
├─ Extensions/
│  └─ FileManager+Extension.swift
├─ Models/
│  ├─ Todo.swift
│  ├─ ToDoError.swift
│  └─ ModalType.swift
├─ ViewModels/
│  ├─ DataStore.swift
│  └─ ToDoFormViewModel.swift
└─ Views/
   ├─ ContentView.swift
   └─ ToDoFormView.swift
```

## Architecture Overview
- **Models**: domain types (`Todo`), errors (`ToDoError`), utility enums (`ModalType`).
- **ViewModels**: `DataStore` manages the to-do list and persistence; `ToDoFormViewModel` manages form logic.
- **Views**: SwiftUI screens and forms, react to changes via `EnvironmentObject`/`@Published`.

## Data & Persistence
- Tasks are stored locally (based on `UserDefaults`/file system). To reset/clear, remove the app or the corresponding `UserDefaults` entries.

## Roadmap
- Filters and sorting
- Search
- Reminders/notifications
- Import/export

## License
Add a LICENSE file if needed (e.g., MIT).
