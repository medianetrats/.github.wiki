# Data Model

The database used by our analytics tool is structured to provide detailed information on Telegram channels and posts. Below is an overview of the available tables and data fields:

### Channels
The channels table stores information about individual Telegram channels. Below are the data fields available for each channel.

| Column               | Type                         | Description                                                                                  |
|----------------------|------------------------------|----------------------------------------------------------------------------------------------|
| `id`                 | `integer`                    | Unique identifier for each channel (Primary Key).                                             |
| `nick`               | `text`          | Unique username/handle of the channel. Must be alphanumeric or contain underscores.           |
| `title`              | `text`          | Full name or title of the channel.                                                           |
| `birthdate`          | `timestamp`| Date when the channel was created.                                                           |
| `subscribers`        | `integer`                    | Number of subscribers the channel has.                                                       |
| `language`                | `integer`                    | Language of channel.                                              |
| `posts`              | `integer`                    | Total number of posts made by the channel.                                                   |
| `is_verified`           | `boolean`                    | Boolean flag indicating if the channel is verified.                                           |
| `real_posts`         | `integer`                    | Number of "real" posts, excluding forwarded or spam posts.                                   |
| `deleted_posts`      | `integer`                    | Number of posts that have been deleted by the channel.                                       |
| `edited_posts`       | `integer`                    | Number of posts that have been edited by the channel.                                        |
| `description`        | `text`                       | Text description of the channel.                                                             |
| `photos`             | `integer`                    | Number of photo attachments in the channel’s posts.                                          |
| `videos`             | `integer`                    | Number of video attachments in the channel’s posts.                                          |
| `files`              | `integer`                    | Number of file attachments in the channel’s posts.                                           |
| `links`              | `integer`                    | Number of external links shared in the channel’s posts.                                      |


### Posts
The posts table contains data about individual posts made by channels. Each post is linked to a channel via a foreign key relationship.

| Column                | Type                         | Description                                                                                  |
|-----------------------|------------------------------|----------------------------------------------------------------------------------------------|
| `id`                  | `integer`                     | Unique identifier for each post (Primary Key).                                                |
| `channel_id`          | `integer`                    | Foreign key linking the post to the `channels` table.                                         |
| `url`                 | `integer`                    | Numeric identifier of the post URL within Telegram.                                           |
| `create_date`         | `timestamp`| Date and time when the post was created.                                                      |
| `views`               | `integer`                    | Number of views the post has received.                                                       |
| `forwarded_channel_id`| `integer`                    | ID of the channel from which the post was forwarded (if applicable).                          |
| `forwarded_url`       | `integer`                    | URL of the forwarded post (if applicable).                                                   |
| `deleted`             | `boolean`                    | Boolean flag indicating if the post has been deleted.                                         |
| `edited`              | `boolean`                    | Boolean flag indicating if the post has been edited.                                          |
| `mentions_id`         | `integer[]`                  | Array of IDs mentioning users or other channels.                                              |
| `contains`            | `integer[]`                  | Array of IDs representing media or content types included in the post (e.g., photos, videos). |



Learn more about how these data points are used in our analytics platform.
