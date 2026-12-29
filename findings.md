# Findings: Is It Urgent?

## 1. The scores

| Experiment (16 train messages) | urgency_match | not_too_late |
|---|---|---|
| always-now | 0.44 (7 of 16) | 1.00 (16 of 16) |
| genesis | 0.69 (11 of 16) | 0.81 (13 of 16) |

## 2. The mistakes of the genesis agent

The agent made 5 mistakes: **2 too early** (Sofia, Ivan) and **3 too late** (Owen, Walter, Dana).

Owen's message worries me most. Water from his tap reached a power strip, and the agent chose `this_week` when Ruth chose `now`. He could get an electric shock or a fire could start while he waits for days. It is also the only mistake that is two levels too late; Walter and Dana are one level too late.

## 3. Ruth's unwritten rules

1. **When a resident is especially vulnerable, such as a newborn or an elderly person, she treats the problem as one level more urgent.**
   - Dana (`now`): "We have a three-week-old baby at home."
   - Walter (`today`): "I am 84 and I can't see the steps."
2. **When a dangerous problem seems to have gone away by itself, she still sends someone now, because nobody knows the cause.**
   - Priya (`now`): "I opened the windows and it's gone now, so there is no rush."
   - Marcus (`now`): "After ten minutes it started moving again by itself."
3. **When water is close to electricity, she sends someone now, even if it is only a small drip.**
   - Helen (`now`): "there is a small drip from the bathroom ceiling, right next to the lamp."
   - Owen (`now`): "There is a power strip in there and it got a bit wet."
4. **When the apartment will be empty for days, she lets a problem that is normally for today wait until later in the week.**
   - Sofia (`this_week`): "We are leaving for a vacation in an hour and we'll be back in ten days."
   - Ivan (`this_week`): "the apartment is empty until the 20th."

The agent matched Ruth on Priya, Marcus and Helen even though these rules are not in the handbook. All 5 of its mistakes come from rules 1, 3 and 4.

## 4. A message to Ruth

Hi Ruth, the agent is not ready to work alone at night. It made the same decision as you on 11 of 16 messages, but in three cases it would have sent help too late, including one where water had reached a power strip. For now, please keep making the night decisions yourself.
