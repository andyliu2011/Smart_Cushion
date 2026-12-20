# Smart Cushion — Science Fair Project File

> Consolidated record of the project decisions and planning discussed so far. This document distinguishes confirmed information, earlier firmware behavior, and proposed experiments. Do not present plans as completed work or invent measurements, dates, or observations.

## 1. Project overview

**Project:** Smart Cushion  
**Type:** Engineering / applied technology prototype  
**Purpose:** A pressure-sensing cushion detects whether someone is sitting or has stood up. A microcontroller tracks sitting and rest periods, displays timing information, and uses a buzzer for reminders.

**Confirmed update:** The pressure cushion sensor is now connected. While the sensor was being shipped from China, a push button was temporarily used to simulate the sitting/standing input.

### Working research question
How does the position of a pressure sensor (front, middle, or back of the cushion) affect the accuracy of sitting/standing detection?

Confirm this remains the final research question before printing.

### Possible hypothesis
A sensor position receiving more consistent body pressure may produce more reliable sitting detection than positions receiving less consistent pressure. This is a hypothesis to test, not a result.

## 2. Prototype and hardware

Previously reviewed firmware details:
- Microcontroller: STC89C52RC
- Clock: 11.0592 MHz
- Timer0 timing: approximately 1 ms tick
- Display: four-digit common-anode display
- Alert: buzzer

### Two buttons in the earlier firmware

| Input | Pin | Earlier purpose |
|---|---|---|
| Button 1 | P1.1 | Simulated sitting / standing while the pressure sensor was unavailable |
| Button 2 | P1.0 | Adjusted required rest duration, 1–10 minutes |

Earlier P1.1 behavior also included:
- Triple press in READY/standby to toggle 1-minute test mode.
- Press/hold of about 250 ms to start sitting timing.

**Verify final firmware:** Once the sensor is connected, confirm whether P1.1 remains in use, whether the button is retained, and whether the special shortcuts still work. Do not claim the sensor is wired to P1.1 without checking the final circuit and code.

### System overview illustration

![Conceptual system overview](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxMDAwIiBoZWlnaHQ9IjUwMCIgdmlld0JveD0iMCAwIDEwMDAgNTAwIj48cmVjdCB3aWR0aD0iMTAwJSIgaGVpZ2h0PSIxMDAlIiBmaWxsPSIjZmFmOWZmIi8+PHRleHQgeD0iNTAwLjAiIHk9IjQyIiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBmb250LWZhbWlseT0iQXJpYWwiIGZvbnQtc2l6ZT0iMjgiIGZvbnQtd2VpZ2h0PSJib2xkIiBmaWxsPSIjMzkyZDYzIj5TWVNURU0gT1ZFUlZJRVc8L3RleHQ+PHJlY3QgeD0iMjAiIHk9IjE2MCIgd2lkdGg9IjIxMCIgaGVpZ2h0PSIxMDAiIHJ4PSIxMiIgZmlsbD0iI2VlZWFmYiIgc3Ryb2tlPSIjNzY2NmFkIiBzdHJva2Utd2lkdGg9IjMiLz48dGV4dCB4PSIxMjUuMCIgeT0iMjE4LjAiIHRleHQtYW5jaG9yPSJtaWRkbGUiIGZvbnQtZmFtaWx5PSJBcmlhbCIgZm9udC1zaXplPSIyMCIgZmlsbD0iIzM5MmQ2MyI+UHJlc3N1cmUgU2Vuc29yPC90ZXh0PjxyZWN0IHg9IjI3MCIgeT0iMTYwIiB3aWR0aD0iMjEwIiBoZWlnaHQ9IjEwMCIgcng9IjEyIiBmaWxsPSIjZWVlYWZiIiBzdHJva2U9IiM3NjY2YWQiIHN0cm9rZS13aWR0aD0iMyIvPjx0ZXh0IHg9IjM3NS4wIiB5PSIyMTguMCIgdGV4dC1hbmNob3I9Im1pZGRsZSIgZm9udC1mYW1pbHk9IkFyaWFsIiBmb250LXNpemU9IjIwIiBmaWxsPSIjMzkyZDYzIj5TVEM4OUM1MlJDPC90ZXh0PjxyZWN0IHg9IjUyMCIgeT0iMTYwIiB3aWR0aD0iMjEwIiBoZWlnaHQ9IjEwMCIgcng9IjEyIiBmaWxsPSIjZWVlYWZiIiBzdHJva2U9IiM3NjY2YWQiIHN0cm9rZS13aWR0aD0iMyIvPjx0ZXh0IHg9IjYyNS4wIiB5PSIyMTguMCIgdGV4dC1hbmNob3I9Im1pZGRsZSIgZm9udC1mYW1pbHk9IkFyaWFsIiBmb250LXNpemU9IjIwIiBmaWxsPSIjMzkyZDYzIj5EaXNwbGF5PC90ZXh0PjxyZWN0IHg9Ijc3MCIgeT0iMTYwIiB3aWR0aD0iMjEwIiBoZWlnaHQ9IjEwMCIgcng9IjEyIiBmaWxsPSIjZWVlYWZiIiBzdHJva2U9IiM3NjY2YWQiIHN0cm9rZS13aWR0aD0iMyIvPjx0ZXh0IHg9Ijg3NS4wIiB5PSIyMTguMCIgdGV4dC1hbmNob3I9Im1pZGRsZSIgZm9udC1mYW1pbHk9IkFyaWFsIiBmb250LXNpemU9IjIwIiBmaWxsPSIjMzkyZDYzIj5CdXp6ZXI8L3RleHQ+PC9zdmc+)

This is a conceptual diagram, not a verified wiring schematic. Check actual pin assignments and circuit connections before using it as a technical schematic.

## 3. Earlier firmware behavior (Timer.c)

Earlier code used four states:
- `READY`
- `SITTING`
- `BREAK`
- `MUST_REST`

Behavior documented from the earlier code:
1. Sitting detection starts or resumes sitting time.
2. Standing pauses sitting timing and begins a rest period.
3. Sitting again before rest completes resumes accumulated sitting time.
4. After rest completes, the next sitting period begins a new cycle.
5. Default sitting limit was 30 minutes.
6. Rest duration could be adjusted from 1 to 10 minutes.
7. Warning beeps occurred in the final 30 seconds, with increasing alerts in the final 10 seconds.
8. Remaining seated after the limit kept the buzzer active to indicate a required break.

These points describe the earlier `Timer.c` version reviewed in discussion. Check the current sensor-connected program before presenting them as current prototype features.

### Earlier firmware state overview

![Earlier firmware states](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxMDAwIiBoZWlnaHQ9IjUwMCIgdmlld0JveD0iMCAwIDEwMDAgNTAwIj48cmVjdCB3aWR0aD0iMTAwJSIgaGVpZ2h0PSIxMDAlIiBmaWxsPSIjZmFmOWZmIi8+PHRleHQgeD0iNTAwLjAiIHk9IjQyIiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBmb250LWZhbWlseT0iQXJpYWwiIGZvbnQtc2l6ZT0iMjgiIGZvbnQtd2VpZ2h0PSJib2xkIiBmaWxsPSIjMzkyZDYzIj5FQVJMSUVSIEZJUk1XQVJFIFNUQVRFUzwvdGV4dD48cmVjdCB4PSI1MCIgeT0iMTgwIiB3aWR0aD0iMTkwIiBoZWlnaHQ9IjkwIiByeD0iMTIiIGZpbGw9IiNlZWVhZmIiIHN0cm9rZT0iIzc2NjZhZCIgc3Ryb2tlLXdpZHRoPSIzIi8+PHRleHQgeD0iMTQ1LjAiIHk9IjIzMy4wIiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBmb250LWZhbWlseT0iQXJpYWwiIGZvbnQtc2l6ZT0iMjAiIGZpbGw9IiMzOTJkNjMiPlJFQURZPC90ZXh0PjxyZWN0IHg9IjMwMCIgeT0iMTgwIiB3aWR0aD0iMTkwIiBoZWlnaHQ9IjkwIiByeD0iMTIiIGZpbGw9IiNlZWVhZmIiIHN0cm9rZT0iIzc2NjZhZCIgc3Ryb2tlLXdpZHRoPSIzIi8+PHRleHQgeD0iMzk1LjAiIHk9IjIzMy4wIiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBmb250LWZhbWlseT0iQXJpYWwiIGZvbnQtc2l6ZT0iMjAiIGZpbGw9IiMzOTJkNjMiPlNJVFRJTkc8L3RleHQ+PHJlY3QgeD0iNTUwIiB5PSIxODAiIHdpZHRoPSIxOTAiIGhlaWdodD0iOTAiIHJ4PSIxMiIgZmlsbD0iI2VlZWFmYiIgc3Ryb2tlPSIjNzY2NmFkIiBzdHJva2Utd2lkdGg9IjMiLz48dGV4dCB4PSI2NDUuMCIgeT0iMjMzLjAiIHRleHQtYW5jaG9yPSJtaWRkbGUiIGZvbnQtZmFtaWx5PSJBcmlhbCIgZm9udC1zaXplPSIyMCIgZmlsbD0iIzM5MmQ2MyI+QlJFQUs8L3RleHQ+PHJlY3QgeD0iODAwIiB5PSIxODAiIHdpZHRoPSIxOTAiIGhlaWdodD0iOTAiIHJ4PSIxMiIgZmlsbD0iI2VlZWFmYiIgc3Ryb2tlPSIjNzY2NmFkIiBzdHJva2Utd2lkdGg9IjMiLz48dGV4dCB4PSI4OTUuMCIgeT0iMjMzLjAiIHRleHQtYW5jaG9yPSJtaWRkbGUiIGZvbnQtZmFtaWx5PSJBcmlhbCIgZm9udC1zaXplPSIyMCIgZmlsbD0iIzM5MmQ2MyI+TVVTVF9SRVNUPC90ZXh0Pjwvc3ZnPg==)

## 4. Science fair exhibition board

Recommended format: tri-fold board about 100 cm wide, illustratively split into 25 cm / 50 cm / 25 cm panels. Adapt to the actual board.

- **Left:** Problem, background research, research question, hypothesis.
- **Center:** Project title, large real prototype photo, system overview, how it works.
- **Right:** Experiment procedure, results, conclusion, limitations, future work.
- **Lower corner:** Attach the physical logbook so judges can remove it and read it.

### Board layout illustration

![Suggested exhibition board layout](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxMDAwIiBoZWlnaHQ9IjUwMCIgdmlld0JveD0iMCAwIDEwMDAgNTAwIj48cmVjdCB3aWR0aD0iMTAwJSIgaGVpZ2h0PSIxMDAlIiBmaWxsPSIjZmFmOWZmIi8+PHRleHQgeD0iNTAwLjAiIHk9IjQyIiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBmb250LWZhbWlseT0iQXJpYWwiIGZvbnQtc2l6ZT0iMjgiIGZvbnQtd2VpZ2h0PSJib2xkIiBmaWxsPSIjMzkyZDYzIj5TTUFSVCBDVVNISU9OIMK3IERJU1BMQVkgQk9BUkQ8L3RleHQ+PHJlY3QgeD0iMzAiIHk9IjEwMCIgd2lkdGg9IjIyMCIgaGVpZ2h0PSIyODAiIHJ4PSIxMiIgZmlsbD0iI2VlZWFmYiIgc3Ryb2tlPSIjNzY2NmFkIiBzdHJva2Utd2lkdGg9IjMiLz48dGV4dCB4PSIxNDAuMCIgeT0iMjQ4LjAiIHRleHQtYW5jaG9yPSJtaWRkbGUiIGZvbnQtZmFtaWx5PSJBcmlhbCIgZm9udC1zaXplPSIyMCIgZmlsbD0iIzM5MmQ2MyI+UHJvYmxlbSAvIFJlc2VhcmNoPC90ZXh0PjxyZWN0IHg9IjI3MCIgeT0iMTAwIiB3aWR0aD0iMjIwIiBoZWlnaHQ9IjI4MCIgcng9IjEyIiBmaWxsPSIjZWVlYWZiIiBzdHJva2U9IiM3NjY2YWQiIHN0cm9rZS13aWR0aD0iMyIvPjx0ZXh0IHg9IjM4MC4wIiB5PSIyNDguMCIgdGV4dC1hbmNob3I9Im1pZGRsZSIgZm9udC1mYW1pbHk9IkFyaWFsIiBmb250LXNpemU9IjIwIiBmaWxsPSIjMzkyZDYzIj5RdWVzdGlvbiAvIEh5cG90aGVzaXM8L3RleHQ+PHJlY3QgeD0iNTEwIiB5PSIxMDAiIHdpZHRoPSIyMjAiIGhlaWdodD0iMjgwIiByeD0iMTIiIGZpbGw9IiNlZWVhZmIiIHN0cm9rZT0iIzc2NjZhZCIgc3Ryb2tlLXdpZHRoPSIzIi8+PHRleHQgeD0iNjIwLjAiIHk9IjI0OC4wIiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBmb250LWZhbWlseT0iQXJpYWwiIGZvbnQtc2l6ZT0iMjAiIGZpbGw9IiMzOTJkNjMiPlByb3RvdHlwZSAvIEhvdyBpdCB3b3JrczwvdGV4dD48cmVjdCB4PSI3NTAiIHk9IjEwMCIgd2lkdGg9IjIyMCIgaGVpZ2h0PSIyODAiIHJ4PSIxMiIgZmlsbD0iI2VlZWFmYiIgc3Ryb2tlPSIjNzY2NmFkIiBzdHJva2Utd2lkdGg9IjMiLz48dGV4dCB4PSI4NjAuMCIgeT0iMjQ4LjAiIHRleHQtYW5jaG9yPSJtaWRkbGUiIGZvbnQtZmFtaWx5PSJBcmlhbCIgZm9udC1zaXplPSIyMCIgZmlsbD0iIzM5MmQ2MyI+RXhwZXJpbWVudCAvIFJlc3VsdHM8L3RleHQ+PHJlY3QgeD0iMzAiIHk9IjQwMCIgd2lkdGg9IjIyMCIgaGVpZ2h0PSI1NSIgcng9IjEyIiBmaWxsPSIjZWVlYWZiIiBzdHJva2U9IiM3NjY2YWQiIHN0cm9rZS13aWR0aD0iMyIvPjx0ZXh0IHg9IjE0MC4wIiB5PSI0MzUuNSIgdGV4dC1hbmNob3I9Im1pZGRsZSIgZm9udC1mYW1pbHk9IkFyaWFsIiBmb250LXNpemU9IjIwIiBmaWxsPSIjMzkyZDYzIj5BdHRhY2hlZCBMb2dib29rPC90ZXh0Pjwvc3ZnPg==)

Suggested visual style: purple, white, and light lavender. Use concise text, labeled photos, and clear diagrams. Include actual team photos of the prototype, sensor, wiring, and test setup. Label illustrations as diagrams; do not present stock or generated images as real prototype photographs.

## 5. Exhibition table

Suggested items:
- Working Smart Cushion prototype.
- Pressure sensor and its placement, if safe and practical to show.
- Controller board, display, and buzzer.
- Exhibition board and attached logbook.
- Small instruction card for judges.

A live demonstration can show the display responding when someone sits and stands, followed by the rest timer. Test the demonstration and ensure it is safe before exhibition day.

## 6. Experiment plan

The proposed investigation compares sensor placement at the **front, middle, and back** of the cushion.

**Independent variable:** Sensor position.  
**Dependent variable:** Sitting/standing detection accuracy.  
**Controlled variables:** Same cushion, sensor, test poses, participant protocol, test procedure, and threshold/settings where possible.

### Proposed test poses
1. Neutral sitting.
2. Leaning forward.
3. Leaning left.
4. Leaning right.
5. Standing / no one sitting.

Earlier planning suggested 10 trials per pose per sensor position: 50 trials per position and 150 trials overall. This is a proposed plan, not completed data.

### Raw data template

| Sensor position | Pose | Trial | Expected state | Detected state | Correct? | Notes |
|---|---|---:|---|---|---|---|
| Front | Neutral sitting | 1 | Sitting | To record | To calculate | |
| Front | Leaning forward | 1 | Sitting | To record | To calculate | |
| Middle | Neutral sitting | 1 | Sitting | To record | To calculate | |
| Back | Neutral sitting | 1 | Sitting | To record | To calculate | |

Record every actual trial. Do not fill in invented results.

**Accuracy (%) = (Number of correct detections / Total trials) × 100**

Calculate accuracy separately for front, middle, and back sensor positions. Explain false positives and false negatives.

## 7. Attached logbook plan

Recommended format: compact A5 notebook or printed booklet, attached with removable hook-and-loop fasteners or stored in a clear document pocket.

Suggested 15-page structure:
1. Cover — title, team members, course, date.
2. Project inspiration.
3. Problem identification.
4. Background research and sources.
5. Research question and hypothesis.
6. Initial design sketch.
7. Materials and components.
8. Circuit / hardware design with actual wiring and pin labels.
9. Programming process and key logic.
10. Prototype development with photos.
11. Challenges and solutions.
12. Experimental procedure and variables.
13. Raw data.
14. Data analysis, calculations, charts.
15. Conclusion and reflection.

### Logbook entry template
- Date (actual or clearly marked retrospective)
- Objective
- Work completed
- Observations / evidence
- Problems encountered
- Changes made and reasons
- Next steps
- Evidence: photo, sketch, code excerpt, or data table

### Reconstructing earlier work honestly
If notes were not made at the time, reconstruct the development history from available code versions, photos, component records, and team messages. Label reconstructed entries **“Retrospective entry”**. Distinguish the date the work happened from the date the entry was written. Never fabricate dates, test results, observations, or challenges.

## 8. Challenges, limitations, future work

One confirmed historical context: the pressure cushion sensor was being shipped from China, so a button temporarily simulated its input during earlier development.

Possible future-work ideas, if still relevant after testing:
- Compare sensor positions and improve detection reliability.
- Calibrate the pressure threshold for different sitting positions.
- Improve physical integration and durability.
- Make display and alerts easier to understand.
- Test reliability across more trials and, if appropriate, more participants.

Only list challenges the team actually encountered. Do not claim future improvements have already been implemented.

## 9. Exhibition checklist

- [ ] Confirm final research question and hypothesis.
- [ ] Verify current firmware against the final source code.
- [ ] Confirm actual sensor wiring and button functions.
- [ ] Photograph the real working prototype.
- [ ] Conduct the experiment and record raw data.
- [ ] Calculate accuracy for each sensor position.
- [ ] Write conclusions based on measured evidence.
- [ ] Assemble and attach the logbook.
- [ ] Test the live demonstration.
- [ ] Label all images, diagrams, and results accurately.

## Appendix: image and diagram notes

The embedded images in this Markdown are illustrative diagrams created for planning:
- System overview: conceptual, not a verified circuit schematic.
- Firmware states: summary of the earlier program version.
- Exhibition board: proposed layout, not a measured construction drawing.

Replace or supplement these with real prototype photographs before the fair.
