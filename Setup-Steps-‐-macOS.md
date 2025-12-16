This is a set of instructions on how to set up this project in macOS.

# GitHub
1. Generate an `ssh-key` for GitHub if you have not done so already by following the steps outlined in [this linked document](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent).
2. Open a Terminal, navigate to your GitHub workspace directory (if applicable), and clone this repository into that folder (SSH recommended in order to use the `ssh-key`, but HTTP and GitHub CLI also work):
```
git clone git@github.com:nrzaman/dragoncon-reminder-bot.git
```

# Installers

1. Install [Homebrew](https://brew.sh/). This will allow you to use the command `brew install` in the Terminal to be able to install most libraries.

# Gradle
1. Open Terminal and navigate to the parent directory of where you cloned the repository.
2. Install `gradle` by using the following command in Terminal:
```
brew install gradle
```

# Docker
1. Open a Terminal window (or use an existing one you have open).
2. Install **Docker** by running:
```
brew install docker
```
3. Install **Colima** by running:
```
brew install colima
```
4. Run the following command to start **Docker**:
```
colima start
```
5. Confirm that **Docker** is running by running the following command in Terminal:
```
docker ps
```

# Environment Variables
1. Grab a [Discord Bot Token](https://discordgsm.com/guide/how-to-get-a-discord-bot-token) from your Discord server.
2. Copy the generated token and add it to your environment variables by using the following command in Terminal:
```
export DISCORD_TOKEN="YOUR TOKEN HERE"
```
3. Grab a [Discord Channel ID](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID#h_01HRSTXPS5FMK2A5SMVSX4JW4E) from the Discord channel that you'd like the bot to be available in.
4. Copy the channel ID and add it to your environment variables by using the following command in Terminal:
```
export DISCORD_CHANNEL_ID="YOUR CHANNEL ID HERE"
```

If you do not want to do either of the above, you may also leverage the example environment file to configure your environment variables:
```bash
   cp .env.example .env
```
Edit `.env` and add your Discord credentials.

# Troubleshooting
If you are attempting to build this code in VS code and are seeing issues recognizing the `org.jsoup` and/or `net.dv8tion.jda` dependencies, please attempt the following:
1. Open the Command Palette by using the keyboard shortcut `Cmd + Shift + P`.
2. Run the following command: `Java: Reload Projects`.
3. If the above command does not resolve the issue, please try the following command: `Java: Clean Java Language Server Workspace`.