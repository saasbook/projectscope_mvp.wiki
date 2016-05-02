# Overview

Each project is represented by a `Project` model.

Each metric is represented by a model. For example, the pull request metric model is named `PullRequest`.

A `Project` has a `:has_one` relationship with each metric model. Similarly, each metric model `:belongs_to` a `Project`.

# Serialization

Currently, serialization is accomplished by delegating the ownership of the serializable model objects to a metric model. Then the `Project` will `:has_many` serializable model objects `:through` the metric model.

An example is the `SlackDataPoint` model object. This model represents a user in the `Project`'s Slack group. Since the number of users in a Slack group is variable, it does not make sense to have a field in the `SlackMetric` model for each user. Instead, `SlackMetric` `:has_many` `SlackDataPoints`. Then the `Project` model can access these data points via `project.slack_data_points`.

# Metric Model Format

A metric model needs to have a `get_data` method that will update the model's fields with new data (e.g. via API calls). The `get_data` method is called by `ProjectsController#index`.