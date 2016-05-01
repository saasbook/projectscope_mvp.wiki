# Code Climate

GPA and Coverage values are extracted directly from parsing the html of the respective badges.

## Score computation

Both GPA and coverage values are normalized. The score is computed as:

`score = 0.5 * normalized GPA + 0.5 * normalized coverage`

## Pull Requests

Pull Request data is gathered from GitHub using the OctoKit GitHub client (from the OctoKit gem), the Daniel's API key stored as the environment variable `GITHUB_KEY`, and the name of the respective project's repo. We fetch the number of pull requests and the number of pull request comments. We then figure out how many comments each pull request has. We then translate this a hash `{:red => XX, :yellow => XX, :green => XX}` where red, yellow, and green map to number of pull requests with 0, 1, and 2 or more comments, respectively.

## Slack Conversation

