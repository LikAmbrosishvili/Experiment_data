# Experiment_data

This repository consists of 4 folders, each containing data from **12 participants**.

# Questions
## Data format
- **Timestamps**: `unix_timestamps` in **milliseconds**

## Question responses
Folder: `$Questions$`

1. **Adversity** (column: `Adversity`)  
   → "What is your level of adversity?"  

2. **Suggestion relevance** (column: `suggestion_relevance`)  
   → "How relevant are the suggestions?"  

   - Both (Adversity + Suggestion relevance) are asked **every 1 minute**  

3. **Suggestion rating** (column: `suggestion_rating`)  
   → "Would you like more or fewer suggestions?"  

   - Asked **after each suggestion**  

4. **Scale**: all responses use **7 levels (0–6)**  

## Event types
- `suggestion_shown` → a suggestion was displayed  
- `accept_clicked` → user accepted a suggestion  
- `reject_clicked` → user rejected a suggestion  
- `submit` → user submitted a pop-up answer (Q1 or Q2)  

## Additional data
- `suggestion_text` → the **exact content** of the shown suggestion  

## CSV columns (example)
| Column               | Meaning                                         |
|----------------------|-------------------------------------------------|
| `unix_timestamp`     | Time in ms since epoch                          |
| `event_type`         | One of: `suggestion_shown`, `accept_clicked`, `reject_clicked`, `submit` |
| `Adversity`          | Answer to Q1: "What is your level of adversity?" (0–6) |
| `suggestion_relevance` | Answer to Q2: "How relevant are the suggestions?" (0–6) |
| `suggestion_rating`  | Answer to Q3: "Would you like more or fewer suggestions?" (0–6) |
| `suggestion_text`    | Text of the displayed suggestion                |

# Output
## Data format
- **Timestamps**:
  - `TimeStampMicroSeconds` — microseconds since epoch (int)
  - `WallClockTime` — human-readable local time (e.g., `YYYY-MM-DD HH:MM:SS.mmm`)
- **Sampling**: one row per gaze sample (irregular depending on device)

## CSV columns
| Column                     | Meaning                                                                 |
|----------------------------|-------------------------------------------------------------------------|
| `WallClockTime`            | Local wall-clock timestamp with milliseconds                            |
| `TimeStampMicroSeconds`    | Unix timestamp in **microseconds**                                      |
| `GazeRelNormCenter_X`      | Normalized gaze X relative to screen center (0 = center; + right)       |
| `GazeRelNormCenter_Y`      | Normalized gaze Y relative to screen center (0 = center; **+ down**)    |
| `GazePixel_X`              | Gaze X in **screen pixels**                                             |
| `GazePixel_Y`              | Gaze Y in **screen pixels**                                             |
| `HeadRotationYawDegrees`   | Head yaw (°); may be empty if not available                             |
| `HeadRotationPitchDegrees` | Head pitch (°); may be empty if not available                           |
| `HeadRotationRollDegrees`  | Head roll (°); may be empty if not available                            |

## Coordinate system
- **Pixel coordinates** (`GazePixel_X`, `GazePixel_Y`): origin is **top-left**; X increases right, Y increases down.  
- **Relative, centered** (`GazeRelNormCenter_*`): `(0,0)` at screen center; X>0 = right, **Y>0 = down**.  

# Sessions
Logs **mouse and keyboard events** into CSV with regular sampling.

## Event types
- `regular_sample` → periodic entry (default every 1 ms)  
- `hover` → mouse moved  
- `click` → mouse clicked  
- `key_press` → key pressed down  
- `key_release` → key released (includes duration)  
- `backspace` → backspace key pressed (`delete=1`)  

## CSV columns
| Column              | Meaning                                 |
|---------------------|-----------------------------------------|
| `local_time`        | Human-readable timestamp                |
| `timestamp`         | Microseconds since epoch                |
| `event_type`        | One of the event types above            |
| `x_coordinate`      | Mouse X coordinate                      |
| `y_coordinate`      | Mouse Y coordinate                      |
| `key`               | Pressed key (empty for mouse events)    |
| `delete`            | 1 if backspace, else 0                  |
| `key_press_duration`| Duration a key was held (on release)    |

## Coordinate system
- `(0,0)` = **bottom-left corner** of the screen  
- **X increases** → right  
- **Y increases** → up  

# Merged
This folder contains combined datasets (`Questions + Output + Sessions`) for integrated analysis of:  
- **Pop-up question answers**  
- **Eye-tracking gaze data**  
- **Mouse/keyboard interaction logs**
