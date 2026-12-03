## API

Separate certain functions under an API that could eventually get called by other tools. Thinking especialy about the AI descriptions: I now have several tools (this, scripts on Home Assistant, the TinyMC app) that make AI descriptions of the same playlists. It would be neat to have a description API that would take into parameter a playlist ID, or a playlist content, whatever makes more sense, create a AI description, and record it for other services to query.

Let's think about what other parts might be interesting to move to the API.

## Updated jobs

Several updates modified the default jobs and led to bugs because the jobs.yaml in existing config did not include the new jobs. Find a way to mitigate that.