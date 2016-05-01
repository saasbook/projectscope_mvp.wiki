## Code Climate

GPA and Coverage values are extracted directly from parsing the html of the respective badges.

Both GPA and coverage values are normalized. The score is computed as:

`score = 0.5 * normalized GPA + 0.5 * normalized coverage`

## Pull Requests

Pull Request data is gathered from GitHub using the OctoKit GitHub client (from the OctoKit gem), the Daniel's API key stored as the environment variable `GITHUB_KEY`, and the name of the respective project's repo. We fetch the number of pull requests and the number of pull request comments. We then figure out how many comments each pull request has. We then translate this a hash `{:red => XX, :yellow => XX, :green => XX}` where red, yellow, and green map to number of pull requests with 0, 1, and 2 or more comments, respectively.

## Slack Conversation

The Slack metric on the left is a heat map of last week's  (Sunday-Saturday) conversation. Each square on the graphic represents a member of the team. The more green the whole graphic is, the more equal the week's conversation is. On the right is the trend of Slack Grades.

The Slack Grade for each week is calculated in three parts, where the sum of all three is at most 100:
* num_messages_total (30 points)- Grades the total number of messages for the whole week. If the total messages is equal or greater than a threshold (default 100), then all points allocated to this part are given. If else, the points value given is: `num_messages*(participation_total/num_message_threshhold)`.
* msg_frequency_total (50 points)- The frequency of messages throughout the week. Grades the number of messages of each day. The number of messages is examined each day. If there are 3 or more messages on a day, `msg_frequency_total/7` points are given for that day, none if otherwise.
* participation_total (20 points)- Grades how equal were the messages distributed using the [[Gini coefficient|https://en.wikipedia.org/wiki/Gini_coefficient]]. The Gini coefficient takes in an array of the number of messages each member has in a week and returns a measurement for the distribution of the array. This value ranges from 0 (completely equal) to 1 (completely unequal). Points given are equal to: `participation_total*(1-gini_coefficient)`.

The score displayed shows the score for last week's conversations while line graph displays the trend for that week and the two weeks prior.