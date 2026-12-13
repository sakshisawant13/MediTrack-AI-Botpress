# MediTrack-AI-Botpress
Autonomous Conversational Medication Management Assistant built on Botpress Studio (SDG 3)

MediTrack AI is an autonomous conversational health and medication reminder assistant built in **Botpress Studio**. It enables users to create, view, track, and delete medication reminders—as well as ask general health-management questions—through natural language.

## Architecture & Workflows
- **`Main` (`Autonomous1`):** Central autonomous orchestrator that handles general health Q&A and routes task intents to modular sub-workflows.
- **`Medication_reminders`:** Captures medication name and schedule time and saves entries to `Medicine_RemainderTable` with status `Active`.
- **`View_reminders`:** Fetches all records from `Medicine_RemainderTable` and formats a numbered medication history list.
- **`Mark_taken`:** Locates a medication by name and updates its `Status` to `Taken`.
- **`Delete_reminder`:** Finds a medication record by name and removes it from the table.
- **`Medicine_RemainderTable`:** Persistent native table storing `Medcine_name`, `Remainder_time`, and `Status`.

## How to Run / Import
1. Download the `.bpz` archive from this repository.
2. Open **Botpress Studio** and create a new bot.
3. Open the top-left menu → **Import / Export** → **Import**, and select the `.bpz` file.
4. Open the **Emulator** to test setting, viewing, updating, and deleting medication reminders.
