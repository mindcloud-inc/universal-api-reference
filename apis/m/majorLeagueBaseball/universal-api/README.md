# <img src="https://images.mindcloud.co/apps/icons/mlb-square-icon_1776455797237.png" alt="Major League Baseball logo" width="28" height="28"> Major League Baseball: Universal API

Access Major League Baseball schedule, game, team, player, standings, stats, draft, and reference data from the public MLB Stats API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/majorLeagueBaseball/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 130
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.mlb.com
- **Vendor API docs:** https://developer.stats.com/docs/read/baseball/mlb

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get attendance](actions/attendance-attendance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/majorLeagueBaseball/actions/attendance-attendance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (130)

### Award

| Action | Operation | Description |
| --- | --- | --- |
| [View awards info](actions/awards-awards.md) | read |  |

### Teams

| Action | Operation | Description |
| --- | --- | --- |
| [Get attendance](actions/attendance-attendance.md) | read |  |
| [View recipients of an award](actions/awards-award-recipients.md) | read |  |
| [Get Broadcasts](actions/broadcast-get-broadcasts.md) | read |  |
| [View conference info](actions/conference-conferences.md) | read |  |
| [Reference List all stat fields](actions/config-aggregate-sort-enum.md) | read |  |
| [List all awards](actions/config-awards.md) | read |  |
| [List all baseball stats](actions/config-baseball-stats.md) | read |  |
| [Reference List all event types](actions/config-event-types.md) | read |  |
| [List fielder detail types](actions/config-fielder-detail-types.md) | read |  |
| [List all status types](actions/config-game-status.md) | read |  |
| [List all game types](actions/config-game-types.md) | read |  |
| [Reference List all hit trajectories](actions/config-gameday-types.md) | read |  |
| [Reference List groupBy types](actions/config-group-by-types.md) | read |  |
| [Reference List all hit trajectories](actions/config-hit-trajectories.md) | read |  |
| [List all job types](actions/config-job-types.md) | read |  |
| [List all support languages](actions/config-languages.md) | read |  |
| [List all possible player league leader types](actions/config-league-leader-types.md) | read |  |
| [List all logical event types](actions/config-logical-events.md) | read |  |
| [List all possible metrics](actions/config-metrics.md) | read |  |
| [List all pitch codes](actions/config-pitch-codes.md) | read |  |
| [List all pitch classification types](actions/config-pitch-types.md) | read |  |
| [List all possible platforms](actions/config-platforms.md) | read |  |
| [List all player status codes](actions/config-player-status-codes.md) | read |  |
| [List all possible positions](actions/config-positions.md) | read |  |
| [List all replay review reasons](actions/config-review-reasons.md) | read |  |
| [List all possible roster types](actions/config-roster-types.md) | read |  |
| [List runner detail types](actions/config-runner-detail-types.md) | read |  |
| [Reference List all event types](actions/config-schedule-event-types.md) | read |  |
| [List all situation codes](actions/config-sit-codes.md) | read |  |
| [List all sky options](actions/config-sky.md) | read |  |
| [List all standings types](actions/config-standings-types.md) | read |  |
| [Reference List all stat fields](actions/config-stat-fields.md) | read |  |
| [List all stat groups](actions/config-stat-groups.md) | read |  |
| [Stats Search Config Endpoint](actions/config-stat-search-config.md) | read |  |
| [Reference List groupBy types](actions/config-stat-search-group-by-types.md) | read |  |
| [List stat search parameters](actions/config-stat-search-params.md) | read |  |
| [List stat search stats](actions/config-stat-search-stats.md) | read |  |
| [List all stat types](actions/config-stat-types.md) | read |  |
| [Reference List all hit trajectories](actions/config-transaction-types.md) | read |  |
| [List all wind direction options](actions/config-wind-direction.md) | read |  |
| [Get division information](actions/division-divisions.md) | read |  |
| [View MLB Drafted Players](actions/draft-draft-picks.md) | read |  |
| [View MLB Draft Prospects](actions/draft-draft-prospects.md) | read |  |
| [Get the last drafted player and the next 5 teams up to pick](actions/draft-latest-draft-picks.md) | read |  |
| [Get game boxscore](actions/game-boxscore.md) | read |  |
| [Get game color diff patch](actions/game-color-diff-patch.md) | read |  |
| [Get game color feed](actions/game-color-feed.md) | read |  |
| [Retrieve all of the color timestamps for a game](actions/game-color-timestamps.md) | read |  |
| [Retrieve all content for a game](actions/game-content.md) | read |  |
| [View a game change log](actions/game-current-game-stats.md) | read |  |
| [Get the context metrics for this game based on its current state](actions/game-get-game-context-metrics.md) | read |  |
| [Get the win probability for this game](actions/game-get-win-probability.md) | read |  |
| [Get game linescore](actions/game-linescore.md) | read |  |
| [Game Get live game status](actions/game-live-game-diff-patch-v1.md) | read |  |
| [Game Get live game status](actions/game-live-game-v1.md) | read |  |
| [Retrieve all of the play timestamps for a game](actions/game-live-timestampv11.md) | read |  |
| [Get game pace](actions/game-pace.md) | read |  |
| [Get game play By Play](actions/game-play-by-play.md) | read |  |
| [Get game uniforms](actions/game-uniforms.md) | read |  |
| [View high/low stats by player or team](actions/highlow-high-low.md) | read |  |
| [View high/low stat types](actions/highlow-high-low-stats.md) | read |  |
| [Home Run Derby View a home run derby object](actions/homerunderby-home-run-derby.md) | read |  |
| [Home Run Derby View a home run derby object](actions/homerunderby-home-run-derby-bracket.md) | read |  |
| [Home Run Derby View a home run derby object](actions/homerunderby-home-run-derby-game-bracket.md) | read |  |
| [Home Run Derby View a home run derby object](actions/homerunderby-home-run-derby-game-pool.md) | read |  |
| [Home Run Derby View a home run derby object](actions/homerunderby-home-run-derby-pool.md) | read |  |
| [Job Get jobs by type](actions/job-datacasters.md) | read |  |
| [Job Get jobs by type](actions/job-get-jobs-by-type.md) | read |  |
| [Job Get jobs by type](actions/job-official-scorers.md) | read |  |
| [Get umpire games](actions/job-umpire-games.md) | read |  |
| [Job Get jobs by type](actions/job-umpires.md) | read |  |
| [View league all-star ballot](actions/league-all-star-ballot.md) | read |  |
| [League View league info](actions/league-all-star-final-vote.md) | read |  |
| [League View league info](actions/league-all-star-write-ins.md) | read |  |
| [League View league info](actions/league-all-stars-final-vote.md) | read |  |
| [League View league info](actions/league-all-stars-write-ins.md) | read |  |
| [View league info](actions/league-league.md) | read |  |
| [View meta values](actions/meta-meta.md) | read |  |
| [View available achievementStatus options](actions/milestones-achievement-statuses.md) | read |  |
| [View available milestoneDurations options](actions/milestones-milestone-durations.md) | read |  |
| [Milestone View available milestoneType options](actions/milestones-milestone-lookups.md) | read |  |
| [View available milestone statistics options](actions/milestones-milestone-statistics.md) | read |  |
| [Milestone View available milestoneType options](actions/milestones-milestone-types.md) | read |  |
| [View pending and achieved milestones](actions/milestones-milestones.md) | read |  |
| [View a players awards](actions/person-award.md) | read |  |
| [View a players change log](actions/person-changes.md) | read |  |
| [Person View a players stats](actions/person-current-game-stats.md) | read |  |
| [Free Agents](actions/person-free-agents.md) | read |  |
| [Person View a players stats](actions/person-game-stats.md) | read |  |
| [View person info](actions/person-get-person.md) | read |  |
| [Person View a players stats](actions/person-person.md) | read |  |
| [View postseason schedule](actions/schedule-postseason.md) | read |  |
| [Schedule View schedule info](actions/schedule-postseason-schedule-series.md) | read |  |
| [Schedule View schedule info](actions/schedule-schedule.md) | read |  |
| [Schedule View schedule info](actions/schedule-schedule-type.md) | read |  |
| [Schedule View schedule info](actions/schedule-tie-games.md) | read |  |
| [Schedule View schedule info](actions/schedule-tune-in.md) | read |  |
| [View all seasons](actions/season-all-seasons.md) | read |  |
| [Season View season info](actions/season-season.md) | read |  |
| [Season View season info](actions/season-seasons.md) | read |  |
| [Get all players for a sport level](actions/sports-sport-players.md) | read |  |
| [List sports](actions/sports-sports.md) | read |  |
| [View standings](actions/standings-base.md) | read |  |
| [View standings for a league](actions/standings-standings.md) | read |  |
| [Stats View stats](actions/stats-grouped-stats.md) | read |  |
| [Get leaders for a statistic](actions/stats-leaders.md) | read |  |
| [Stats View stats](actions/stats-stats.md) | read |  |
| [View stat streaks](actions/stats-streaks.md) | read |  |
| [View streaks](actions/streaks-get-streaks.md) | read |  |
| [View streaks parameter options](actions/streaks-high-low-stats.md) | read |  |
| [Team View team and affiliate teams](actions/team-affiliates.md) | read |  |
| [Team View historical records for a list of teams](actions/team-all-teams.md) | read |  |
| [View all team alumni](actions/team-alumni.md) | read |  |
| [View all coaches for a team](actions/team-coaches.md) | read |  |
| [Team View historical records for a list of teams](actions/team-history.md) | read |  |
| [View in](actions/team-leaders.md) | read |  |
| [View team personnel](actions/team-personnel.md) | read |  |
| [View a teams info](actions/team-roster.md) | read |  |
| [View team roster](actions/team-roster-base.md) | read |  |
| [View a teams stats](actions/team-stats.md) | read |  |
| [View leaders for team stats](actions/team-stats-leaders.md) | read |  |
| [View team info](actions/team-team.md) | read |  |
| [Team View team and affiliate teams](actions/team-team-affiliates.md) | read |  |
| [View team stats](actions/team-team-stats.md) | read |  |
| [View info for all teams](actions/team-teams.md) | read |  |
| [Get team uniforms](actions/team-uniforms.md) | read |  |
| [Update Alumni](actions/team-update-alumni.md) | read |  |
| [List transactions](actions/transactions-transactions.md) | read |  |
| [View venues](actions/venue-venues.md) | read |  |

