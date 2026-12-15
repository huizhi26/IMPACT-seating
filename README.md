# IMPACT Seating

A 3D seating planner for the IMPACTs lab (3rd floor, rooms F340 to F343), KAIST Cho Chun Shik Graduate School of Mobility.

## What it does

- Shows the lab in 3D and 2D: 16 cubicle clusters (#1 to #16), the corridor and the office.
- **Seating** tab: everyone's desk, with a search box and team filters.
- **Shuffle** button: reassigns seats by the IMPACT rules and animates everyone walking to their new desk:
  - one member from each lab per cluster (TUPA and MINDS fixed one each)
  - at most one KORAIL student per cluster
  - Korean:international aims for 2:2, with up to two 3:1 clusters and never 4:0 or 0:4
- **Moves** tab: who moved where after a shuffle.
- Everyday life: people work, visit labmates for a chat at their desk or in the corridor, fetch water from the pantry, stretch, nap, snack, chat with their neighbour, and leave or arrive (View → Activity).
- Lighting follows Korea time automatically (View → Light → Auto (KST)).
- Christmas decorations for the season.

## Files

| File | Purpose |
|---|---|
| `index.html` | Page and styles |
| `app.js` | The planner app |
| `plan.js` | The lab layout, members and current seating |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Publish on GitHub Pages

1. Create a new repository on GitHub, for example `impact-seating`.
2. Upload all files in this folder, including `.nojekyll`, to the repository root.
3. Go to **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then **Save**.
4. After a minute or two the site is live at `https://<your-username>.github.io/impact-seating/`.

You can also open `index.html` through any static web server. Opening it directly from disk may not work in every browser.

## Updating the seating

Changes made on the site are saved only in that visitor's browser. To change what everyone sees, edit `plan.js` and change `IMPACT_PLAN_REV` to a new value, such as today's date, so browsers load the new plan instead of their saved copy.
