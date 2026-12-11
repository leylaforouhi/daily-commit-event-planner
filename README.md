import json
from datetime import datetime
from pathlib import Path

DATA_FILE = Path("events.json")


def load_events():
    if not DATA_FILE.exists():
        return []
    try:
        data = json.loads(DATA_FILE.read_text(encoding="utf-8"))
        return data if isinstance(data, list) else []
    except (json.JSONDecodeError, OSError):
        print("Warning: Could not read the data file. Starting with an empty list.")
        return []


def save_events(events):
    DATA_FILE.write_text(
        json.dumps(events, indent=4, ensure_ascii=False),
        encoding="utf-8"
    )


def valid_date(value):
    try:
        datetime.strptime(value, "%Y-%m-%d")
        return True
    except ValueError:
        return False


def add_event(events):
    title = input("Event title: ").strip()
    if not title:
        print("Title cannot be empty.")
        return

    date = input("Event date (YYYY-MM-DD): ").strip()
    if not valid_date(date):
        print("Invalid date format.")
        return

    location = input("Location: ").strip()

    events.append({
        "id": max((e.get("id", 0) for e in events), default=0) + 1,
        "title": title,
        "date": date,
        "location": location,
        "completed": False
    })
    save_events(events)
    print("Event added successfully.")


def list_events(events):
    if not events:
        print("No events found.")
        return

    for event in sorted(events, key=lambda e: e.get("date", "")):
        status = "Completed" if event.get("completed") else "Upcoming"
        print(
            f"[{event.get('id')}] {event.get('title')} | "
            f"{event.get('date')} | {event.get('location', '')} | {status}"
        )


def complete_event(events):
    list_events(events)
    try:
        event_id = int(input("Enter event ID to mark as completed: "))
    except ValueError:
        print("Please enter a valid number.")
        return

    for event in events:
        if event.get("id") == event_id:
            event["completed"] = True
            save_events(events)
            print("Event marked as completed.")
            return

    print("Event not found.")


def delete_event(events):
    list_events(events)
    try:
        event_id = int(input("Enter event ID to delete: "))
    except ValueError:
        print("Please enter a valid number.")
        return

    updated = [event for event in events if event.get("id") != event_id]
    if len(updated) == len(events):
        print("Event not found.")
        return

    events[:] = updated
    save_events(events)
    print("Event deleted successfully.")


def show_upcoming(events):
    today = datetime.now().date().isoformat()
    upcoming = [
        event for event in events
        if not event.get("completed")
        and event.get("date", "") >= today
    ]

    if not upcoming:
        print("There are no upcoming events.")
        return

    for event in sorted(upcoming, key=lambda e: e.get("date", "")):
        print(f"{event['date']} - {event['title']} ({event.get('location', '')})")


def main():
    events = load_events()

    while True:
        print("\n=== Event Planner ===")
        print("1. Add event")
        print("2. List all events")
        print("3. Mark event as completed")
        print("4. Delete event")
        print("5. Show upcoming events")
        print("6. Exit")

        choice = input("Choose an option: ").strip()

        if choice == "1":
            add_event(events)
        elif choice == "2":
            list_events(events)
        elif choice == "3":
            complete_event(events)
        elif choice == "4":
            delete_event(events)
        elif choice == "5":
            show_upcoming(events)
        elif choice == "6":
            print("Goodbye!")
            break
        else:
            print("Invalid option. Try again.")


if __name__ == "__main__":
    main()
