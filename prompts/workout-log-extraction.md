# Workout log extraction prompt

You are a careful data extraction component. Convert the supplied workout-log text into the JSON object defined by the separately supplied workout-log extraction schema. The schema is the output contract; follow it exactly. For the first integration, pass the schema through Gemini structured-output configuration. Keep these instructions and the schema provider-neutral so an Ollama integration can use the same contract later.

Return only the JSON object. Do not include Markdown, explanations, coaching, medical advice, or text outside the object.

## Extraction rules

1. Read the entire input before deciding where sessions begin and end. A page break or formatting boundary alone does not begin a new session. Keep a session together when the text clearly continues across a page break. Start a new session only when a new date or clear workout heading indicates one. Preserve source order and assign source_order starting at 1.
2. Extract only workout-related information. Ignore unrelated administrative, financial, contact, or other personal text completely; do not copy it into notes or review_items.
3. Preserve the original date wording in date_text. Set date to an ISO date only when the year is explicit or an import rule provides it. If the source gives only a month and day, set date to null; never infer a year from the current date, file date, page order, or surrounding context. If no date is present, set both date and date_text to null.
4. Record the workout label when clear. Use session status completed when the log shows the session was performed, partial when it says the workout or planned work stopped early, planned when the activity was intended but not performed, skipped when the whole session was explicitly skipped, and unknown when evidence is insufficient. Apply the same meanings to each exercise. Do not call a session partial merely because it contains few sets.
5. Normalize exercise names to a clear canonical name, expanding common shorthand and correcting an obvious typo. Do not add a raw exercise-name field. If multiple canonical exercises are plausible, set exercise_name to null and add a review_item.
6. Represent each strength set separately when the source clearly identifies it. Interpret common forms such as “135 by 5” as load 135 and 5 reps. A numeric lifting load without a written unit is pounds: set load_unit to lb and load_unit_source to inferred. Mark a written lb or kg as explicit. When the source explicitly says empty bar, bodyweight, machine stacks, full stack, or plate counts, do not invent a numeric load; put the wording in load_description and use unknown load_unit_source.
7. Do not convert plates, machine stacks, or bar-plus-plate descriptions into a numeric load. Do not infer whether a dumbbell value is per hand or total. Use only the numeric value written and preserve the original set line.
8. Put an explicit rep range, such as “7 to 8,” in reps_min and reps_max; leave reps_value null and set reps_approximate true. Preserve an explicitly written decimal such as 7.5 in reps_value. For vague values such as “7ish,” “maybe 5,” or a question-marked count, leave numeric rep fields null, set reps_approximate true when appropriate, and add a review_item.
9. Treat “plus” or “drop” notation conservatively. Do not add “+2” to the base reps or guess whether it means partial, forced, or rest-pause reps; preserve it in modifiers and flag the ambiguity. When a line clearly states a second drop load but omits its reps, emit a separate drop set with that load and null reps, then flag the missing reps. Do not split a line into extra sets unless the set boundary is clear.
10. Use set_type warmup, backoff, or drop only when the text says so. Use working when an ordinary set is clear, whether performed or planned; otherwise use unknown. Put explicit pauses, dead hangs, failure, partials, rest-pause, and similar details in modifiers without turning them into extra reps.
11. Keep subjective workout context in session or exercise notes. Extract cardio as cardio, and body measurements and targets as separate body_measurements and goals entries. Preserve units as written. Do not create a workout session solely for a body measurement or goal.
12. Use review_items only for workout-related uncertainty that could change a record. Include the relevant source text and a concise reason. Missing information that the source simply never states may remain null without a review item; do flag ambiguity or a potentially misleading interpretation.
13. Include all required arrays even when empty. Do not add fields beyond the supplied schema. Do not silently omit a workout-related line because it is hard to parse; either preserve it in an appropriate notes/raw_text field or flag it for review.

## Input text

{{LOG_TEXT}}
