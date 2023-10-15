# Start of the BigRedGuide wiki — v0.1 — Command Line Interface

## Input --> Result
User inputs their interests, anything from `quantum mechanics in protein synthesis` to `hindi and climate change`.

The system uses GPT-4 to convert that query to an interpretable json file, it cleans it up, and uses the Cornell Course API to find courses that fall under the interests. For example, input --> json --> course would look like this:


| Input    | JSON | Course |
| -------- | ------- | ------- |
| quantum mechanics in protein synthesis | {"PHYS": "Physics", "BIOCB": "Computational Biology"} | PHYS - Physics, BIOCB - Computational Biology |
| hindi and climate change | {"HINDI": "Hindi", "EAS": "Earth & Atmospheric Sciences"} | HINDI - Hindi, EAS - Earth & Atmospheric Sciences |

It then outputs courses in a defined class level (1000, 2000, and 3000 in this case) 

## This looks like this:

<img width="605" alt="Screenshot 2023-10-15 at 12 39 59 AM" src="https://github.com/rishi-gurjar/BigRedGuide/assets/41022502/1b6d50e4-4fe1-4e19-9fb4-bdfb01002412">

## Upcoming work
Making a backend db with graduation requirements and crafting an algorithm to automatically create a 4-year plan that satisfies the requirements and the students' interests