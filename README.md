# Pillar Pond

The digital companion to the shared vision activity at the HCAI Faculty Kick Off (January 7, 2027). After the room builds the pillars on the wall, someone at the front types them in here so the work lives on after the butcher paper comes down.

## Three steps

1. **Name the pillars + duck vote.** Type in each cluster from the wall. Everyone has 3 ducks in their own color. Tap your duck under a pillar to vote.
2. **Map the courses.** Courses run across, pillars run down. Tap a square once to float the instructor's duck there ("touches it"), twice for "core to the course," and three times to clear it. The page points out pillars with no course yet, and pillars only one course covers.
3. **Tight or loose?** Pick a pillar and add the room's sticky notes as lily pads in three bands: every course does this, every course touches it its own way, or your course, your call. Arrows drift a pad tighter or looser.

## How saving works

- Everything saves automatically in the browser you're using. Run it from one laptop at the front of the room.
- **Save snapshot** downloads a `.json` file of the whole pond. **Load snapshot** brings one back.
- To share the finished pond with everyone, rename a snapshot to `data.json` and commit it next to `index.html`. Anyone opening the site for the first time sees that version.
- **Clear the pond** (tap twice) starts over with the five teaching faculty's course columns ready to go.
- **Restore sample pond** (tap twice) brings back the example pillars, votes, course map, and lily pads, so you can demo it again.

## Deploying

It's one static `index.html`, like Flip a Duck. Push this folder to a GitHub repo and turn on GitHub Pages.
