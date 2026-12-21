# How Good Are Point Spreads?

Project website for the [NFL Lines Pipeline](https://github.com/harpereskey/nfl-lines-pipeline), which measures how far NFL point spreads landed from the final score over 27 seasons.

I built this project with Claude Code, to learn the tool and teach myself along the way.

The site is a single file, `index.html`, with no build step. Open it in a browser to view it.

## Where the numbers come from

Every figure comes from `models.games` in the pipeline, limited to completed seasons (1999-2025). The season comparison is `analysis/season_phase.sql`. The football field chart groups `result - spread_line` into 3-point bins:

```sql
select floor((result - spread_line + 1.5) / 3) * 3 as bin, count(*) as games
from models.games
where season <= 2025
group by bin
order by bin
```

Data: [nflverse](https://github.com/nflverse).
