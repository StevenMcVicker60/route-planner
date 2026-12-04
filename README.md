# Route planner

One-page tool for someone who drives to several sites a day: paste or type the stops, mark any set appointment
times, and it finds the order with the least driving, shows the day as a timeline and a map, and opens the
route in Google Maps.

- Plain HTML, no build. Run locally: `python3 -m http.server` in this folder.
- Free services, no keys: Photon (address lookup), OSRM demo server (drive times + route line), OpenStreetMap tiles.
  The OSRM demo server is for light use; fine for one person's daily plan.
- Best order: exact search up to 9 stops, local search (2-opt + move) above that. Set times are kept; arriving
  early waits, late stops are flagged in red.
- Data stays in the browser (localStorage). Cannot run as a Claude artifact: artifacts block calls to other sites.
