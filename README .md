# SeatCraft (Stage 3 prototype)

Exam seating tool. Runs in the browser, no server.

## How to try it
1. Click "Preset 115".
2. Click "Auto assign".
3. Check the penalty breakdown.
4. Swap two seats by clicking one, then the other.
5. Change mode to "broken bench", click a bench, then "Fix / improve".
6. Find a roll number, then "Print room".

## What works
- Preset roster and CSV upload (roll,name,subject,acc)
- 3 sample rooms with broken benches, pillars and accessible seats
- Room editor
- Auto assign with swap-and-improve
- Penalty score with breakdown per rule
- Manual seat swap with before/after score
- Fix after a broken bench or late student
- Print chart and roll number lookup

## What is left
- Ground floor, aisle and extra space needs
- CSV export of the plan
- Room layouts and rule weights in JSON files (now inside the code)
- Adding rooms / changing rows and columns from the screen
- Real classroom layouts and exam cell rules (current data is sample data)
- Comparison with a past hand-made plan, and exam cell feedback
- Data is lost on page refresh
