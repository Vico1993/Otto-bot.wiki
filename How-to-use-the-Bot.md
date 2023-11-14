# Bot Commands Documentation

The bot is designed to listen to RSS feeds based on specific user-defined tags in a group chat. It selectively sends articles matching these tags to the channel, and each channel can maintain its own list of RSS feeds.

## Available Commands

### /help
- **Description:** Will display all the information about the bot
- **Usage:** `/help`

### /hello
- **Description:** Initiates a greeting message from the bot.
- **Usage:** `/hello`

### /ping
- **Description:** A simple command that prompts the bot to respond with "pong."
- **Usage:** `/ping`

### /start
- **Description:** Signals the start of the interaction with the bot, enabling it to listen to commands.
- **Usage:** `/start`

### Feeds Management

#### /feeds
- **Description:** Displays a list of all the feeds the bot is currently listening to in the chat.
- **Usage:** `/feeds`

#### /feedsadd <url>
- **Description:** Allows users to add a new RSS feed to the bot's listening list in the chat.
- **Usage:** `/feedsadd <url>`

#### /feedsdisabled
- **Description:** Permits the removal of a specific feed that the bot is currently listening to in the chat.
- **Usage:** `/feedsdisabled`

### Tags Management

#### /tags
- **Description:** Lists all the tags the bot is searching for in the chat.
- **Usage:** `/tags`

#### /tagsadd <tag>
- **Description:** Adds a new tag for the bot to track in the articles it fetches from feeds.
- **Usage:** `/tagsadd <tag>`

#### /tagsdelete <tag>
- **Description:** Removes a specified tag from the bot's tracking list.
- **Usage:** `/tagsdelete <tag>`


**Note:** The bot operates exclusively within group chats and cannot be used for private conversations.

**Note:** You need to use `/start` before anything else
