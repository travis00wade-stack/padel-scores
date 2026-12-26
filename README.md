# Padel score sheet

An installable web app for social padel: rotating partners, automatic schedule, live leaderboard. No account needed.

App: https://travis00wade-stack.github.io/padel-scores/

## How the winner is decided

1. Each player gets the games their team won in every match.
2. Average = total games won / matches played. Highest average wins.
3. Tie-break 1: win rate, with a draw counting as half a win.
4. Tie-break 2: average game difference per match.

## Notes

- Plain HTML, CSS and JavaScript. No build step.
- Scores are stored on the phone. The share link carries a copy of the session after the `#`, which is not sent to the server.
- The Barlow font is used under the licence in `FONT-LICENSE.txt`.
