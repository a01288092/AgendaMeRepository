# Agenda Python - Final agenda.py

This README describes the file `Final agenda.py`, a graphical agenda application written in Python.

## Description

`Final agenda.py` is a personal agenda built with Tkinter that allows you to manage daily events and save them to a JSON file (`eventos.json`). It also supports importing and exporting events in CSV format.

## Features

- Add events with:
  - date in `YYYY-MM-DD` format
  - title
  - optional description
- Display events sorted by date
- Search events by keyword in title or description
- Mark events as completed or pending
- Delete events
- Export events to `eventos.csv`
- Import events from `eventos.csv`

## Requirements

- Python 3.x
- `pandas` library

Install the required dependency:

```bash
pip install pandas
```

## Usage

Run the application from the terminal:

```bash
python "Final agenda.py"
```

## How to use

1. Enter the event date in `YYYY-MM-DD` format.
2. Type a title for the event.
3. Add an optional description.
4. Press the `➕ Agregar` button to save the event.
5. Use the `Buscar` field to filter events by keywords.
6. Select an event in the list and press `✓ Completar` to mark it or `🗑️ Eliminar` to delete it.
7. Use `📤 Exportar CSV` and `📥 Importar CSV` to manage events in CSV format.

## Important files

- `Final agenda.py`: main agenda code.
- `eventos.json`: file where events are stored.
- `eventos.csv`: file used to export and import events.

## Notes

- If `eventos.json` does not exist, the application creates it automatically.
- The CSV file must contain columns such as `id`, `fecha`, `titulo`, `descripcion`, and `completado` to import correctly.
- The date format must be `YYYY-MM-DD`.

## Support

- Make sure `pandas` is installed.
- Verify you have read and write permissions in the directory.
- If CSV import fails, check that the file has the correct format and does not contain empty dates.