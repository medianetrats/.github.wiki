# Data Model

The database used by our analytics tool is structured to provide detailed information on Telegram channels and posts. Below is an overview of the available tables and data fields:

### Channels
The channels table stores information about individual Telegram channels. Below are the data fields available for each channel.

| Column               | Type                         | Example                               | Description                                                                                  |
|----------------------|------------------------------|---------------------------------------|----------------------------------------------------------------------------------------------|
| `id`                 | `integer`                    | `23573`                                   | Our (not telegram) unique identifier for each channel                                             |
| `telegram_id`                  | `integer`                     | `10`                                | Unique identifier for each post in Telegram DB                                                |
| `nick`               | `varchar`          | `telegram`                        | Unique username of the channel           |
| `title`              | `varchar`          | `Telegram News`                        | Full name/title of the channel                                                           |
| `description`        | `text`                       | `Official Telegram channel`   | Text description of the channel                      
| `birthdate`          | `timestamp`| `2015-09-21 10:35:00`                 | Date when the channel was created                                                           |
| `subscribers`        | `integer`                    | `12910277`                               | Number of subscribers the channel has                                                       |                                            |
| `is_verified`           | `boolean`                    | `true`                                | Boolean flag indicating if the channel has verified mark (✓)                                       |
| `posts`              | `integer`                    | `339`                                 | Total number of posts made by the channel                                                   |
| `real_posts`         | `integer`                    | `212`                                 | Number of "real" posts, excluding deleted                                   |
| `deleted_posts`      | `integer`                    | `34`                                  | Number of posts that have been deleted by the channel                                       |
| `edited_posts`       | `integer`                    | `7`                                  | Number of posts that have been edited by the channel                                        |
| `photos`             | `integer`                    | `10`                                  | Number of photo attachments in the channel’s posts                                          |
| `videos`             | `integer`                    | `139`                                  | Number of video attachments in the channel’s posts                                          |
| `files`              | `integer`                    | `0`                                  | Number of file attachments in the channel’s posts                                           |
| `links`              | `integer`                    | `259`                                 | Number of external links shared in the channel’s posts                                      |

### Posts
The posts table contains data about individual posts made by channels. Each post is linked to a channel via a foreign key relationship.

| Column                | Type                         | Example                               | Description                                                                                  |
|-----------------------|------------------------------|---------------------------------------|----------------------------------------------------------------------------------------------|
| `id`                  | `integer`                     | `1001`                                | Unique identifier for each post in our DB                                                |
| `channel_id`          | `integer`                    | `23573`                                   | Foreign key linking the post to the `channels` table                                         |
| `url`                 | `integer`                    | `567890`                              | Numeric identifier of the post URL within Telegram                                           |
| `create_date`         | `timestamp`| `2023-01-22 14:30:00`                 | Date and time when the post was created                                                      |
| `views`               | `integer`                    | `1246747`                               | Number of views the post has received                                                       |
| `forwarded_channel_id`| `integer`                    | `73`    | ID of the channel from which the post was forwarded                          |
| `forwarded_url`       | `integer`                    | `345678`                              | URL of the forwarded post                                                   |
| `id_deleted`             | `boolean`                    | `false`                               | Boolean flag indicating if the post has been deleted                                         |
| `id_edited`              | `boolean`                    | `true`                                | Boolean flag indicating if the post has been edited                                          |
| `mentions_id`         | `integer[]`                  | `[1867, 368, 87]`                     | Array of channel_IDs mentioning other channels                                              |
| `contains`            | `integer[]`                  | `[12, 13]` | Array of IDs representing post urls that are attachments included in the post |
| `contents`            | `varchar`                  | example below | HTML contents of post |

We store full HTML contents of each post. For example:

`<div class="tgme_widget_message_text js-message_text before_footer" dir="auto"><b>RTMP Streams on Android.</b> Telegram for Android now supports<b> livestreaming with RTMP</b>.<br><br>This allows users to <b>generate a stream key</b> and connect the video feed to <b>popular apps</b>.<br><br>October Features<br><a href="https://t.me/telegram/335" target="_blank" rel="noopener" onclick="return confirm('Open this link?\n\n'+this.href);">1</a> •&nbsp;<a href="https://t.me/telegram/336" target="_blank" rel="noopener" onclick="return confirm('Open this link?\n\n'+this.href);">2</a> • <a href="https://t.me/telegram/337" target="_blank" rel="noopener" onclick="return confirm('Open this link?\n\n'+this.href);">3</a> •&nbsp;<b>4</b> •&nbsp;<a href="https://t.me/telegram/339" target="_blank" rel="noopener" onclick="return confirm('Open this link?\n\n'+this.href);">More</a><span style="display: inline-block; width: 93px;"></span></div>`

Learn more about how these data points are used in our analytics platform.
