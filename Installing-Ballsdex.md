# 1. Install requirements

You need to install [git](https://git-scm.com/downloads) on your computer.

When installing git, be sure to choose the option that says "Git from the command line and also for 3rd-party software". Leave the other options to their default values.

# 2. Create a Discord bot account

You must first setup a Discord bot account. You can follow [discord.py's tutorial](https://discordpy.readthedocs.io/en/latest/discord.html) to create and invite your bot.

For now, don't copy your token, but keep the page open.

Once this is configured, you also **need to enable message content intent**. Go to the "Bot" tab of your application, scroll down to "Privileged intents" and tick "Message content".

> [!TIP]
> You can fill the description of your application, it will appear under the "About me" section.

# 3. Download the bot

## Windows

1. Right-click in the place where you want to install the bot, for instance your desktop, and select "Git bash here".

2. Paste the following command:
   ```
   git clone https://github.com/eastgermany1848/BallsDex-DiscordBot.git
   ```

A folder named `BallsDex-DiscordBot` should have appeared. If not, right-click and hit "Refresh".

## macOS/Linux

1. Open the terminal app and navigate to the folder where you want to install the bot using the `cd` command. For instance, if you want to install the bot in your desktop, type `cd Desktop`.

2. Paste the following command:
   ```
   git clone https://github.com/eastgermany1848/BallsDex-DiscordBot.git
   ```

A folder named `BallsDex-DiscordBot` should have appeared.

# 4. Installing the bot

1. Install [PostgreSQL](https://www.postgresql.org/download/) and turn the server on.
   - You must create a user and a database. You can use the command line tools or use a GUI like [pgAdmin](https://www.pgadmin.org/).
2. Install [Redis](https://github.com/zkteco-home/redis-windows/releases/tag/7.4.0) and turn the server on.
2. Install [Python 3.13](https://www.python.org/downloads/) at least.
3. Open a command prompt and navigate to the bot's folder.
   - **Windows:** Open the folder, then in the explorer's navigation bar, write "powershell".
   - **macOS/Linux:** Open the terminal and use `cd <folder>` to navigate (for instance `cd Desktop/BallsDex-DiscordBot`).
4. Run `python -m venv venv`.
5. Run `pip install -U -r requirements.txt`.
6. To generate the configuration file, run `python -m ballsdex --reset-settings`. The following text should appear, and the process will exit:

   ![image](https://user-images.githubusercontent.com/23153234/227784222-060decdf-87c0-46c8-a69c-1f339bf90d9e.png)

# 5. Configure the bot

Open the new `config.yml` file with the editor of your choice. I recommend using [Visual Studio Code](https://code.visualstudio.com/) to get autocompletion and error highlighting.

> [!TIP]
> In YAML files, everything after a `#` is a comment. Those lines are here to document and help you understand the possible values.

1. Go back to the Discord developer portal and click "Reset Token" to obtain a new one. Copy and paste it right after `discord-token: `. Make sure that there is a space between `discord-token:` and your token, otherwise it will not work.

> [!CAUTION]
> **Do not share your token!** It is the password of your bot, and allows anyone full access to its account if shared. Be sure to keep it secure, and immediately reset if you think it leaked.

2. The `about` section defines a few traits of the `/about` command. Feel free to change the `description` and the `discord-invite`.

3. You can change `collectible-name` which will replace the word `countryball` in the bot. For instance if you set "rock", the bot will say "A wild rock spawned!" 

4. `bot-name` is used in various places like `/about` or `/balls completion`.

5. The `admin` section configures the `/admin` command. This command is only enabled in specific servers for specific roles.

   1. `guild-ids` is for the servers where you want to enable the `/admin` command. Copy the IDs of the servers you want, and paste them

   2. `root-role-ids` is for the roles IDs which will get **full** access to the `/admin` command, granting the ability to spawn or give balls and control blacklist.

   3. `admin-role-ids` is for the role IDs which will get **partial** access to the `/admin` command. Their access will be limited to blacklist control and seeing shared servers.

> [!NOTE]
> **General notice about IDs**
>
> To obtain an ID, [enable developer mode](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-) and right click a server or a role, then select "Copy ID".
>
> If you have just one ID, put it like this (for instance guild IDs)
> ```yaml
> guild-ids:
>   - 1049118743101452329
> ```
>
> If you have multiple IDs, they should be placed like this (for instance role IDs here):
> ```yaml
> root-role-ids:
>   - 1049119446372986921
>   - 1049119786988212296
> ```

There may be other configuration values added over time, look at the comment to understand what they do. If an option is unclear to you, you should leave it to its default value.

<details>
<summary>Here's the <code>config.yml</code> file from Ballsdex if you want to compare and troubleshoot eventual issues:</summary>

```yml
# yaml-language-server: $schema=json-config-ref.json

# paste the bot token after regenerating it here
discord-token: INSERT_TOKEN_HERE

# prefix for old-style text commands, mostly unused
text-prefix: b.

# define the elements given with the /about command
about:

  # define the beginning of the description of /about
  # the other parts is automatically generated
  description: >
    Collect countryballs on Discord, exchange them and battle with friends!

  # override this if you have a fork
  github-link: https://github.com/laggron42/BallsDex-DiscordBot

  # valid invite for a Discord server
  discord-invite: https://discord.gg/ballsdex  # BallsDex official server

  terms-of-service: https://gist.github.com/laggron42/52ae099c55c6ee1320a260b0a3ecac4e
  privacy-policy: https://gist.github.com/laggron42/1eaa122013120cdfcc6d27f9485fe0bf

postgres_url:

redis_url:

# override the name "countryballs" in the bot
collectible-name: countryball

# override the name "BallsDex" in the bot
bot-name: BallsDex

# players group cog command name
# this is /balls by default, but you can change it for /animals or /rocks for example
players-group-cog-name: balls

# enables the /admin command
admin-command:

  # all items here are list of IDs. example on how to write IDs in a list:
  # guild-ids:
  #   - 1049118743101452329
  #   - 1078701108500897923

  # list of guild IDs where /admin should be registered
  guild-ids:
    - 1049118743101452329

  # list of role IDs having full access to /admin
  root-role-ids:
    - 1049119446372986921
    - 1049119786988212296
    - 1095015474846248970

  # list of role IDs having partial access to /admin
  admin-role-ids:
    - 1073775485840003102
    - 1073776116898218036

packages:
  - ballsdex.packages.admin
  - ballsdex.packages.balls
  - ballsdex.packages.config
  - ballsdex.packages.countryballs
  - ballsdex.packages.info
  - ballsdex.packages.players
  - ballsdex.packages.trade

# prometheus metrics collection, leave disabled if you don't know what this is
prometheus:
  enabled: true
  host: "0.0.0.0"
  port: 15260


# manage bot ownership
owners:
  # if enabled and the application is under a team, all team members will be considered as owners
  team-members-are-owners: true

  # a list of IDs that must be considered owners in addition to the application/team owner
  co-owners:
```
</details>

Now we should be ready for the next part.

# 6. Run the bot
1. Open a command prompt and navigate to the bot's folder
   - **Windows:** Open the folder, then in the explorer's navigation bar, write "powershell"
   - **macOS/Linux:** Open the terminal and use `cd <folder>` to navigate (for instance `cd Desktop/BallsDex-DiscordBot`)
2. Run `poetry shell`
3. Put the `postgres_url`so that it points to your PostgreSQL server in this format: `postgres://user:password@localhost:5432/database` in the config.yml. Just like the discord-token in the 5th step.
4. You can add the `redis_url`so that it points to your Redis server in this format: `redis://ip/` in the config.yml. Just like the discord-token in the 5th step (for instance `redis://127.0.0.1/`).
4. Start the bot with `python3 -m ballsdex`.
   - You can look for additional starting options by running `python -m ballsdex -h`, there's a full CLI available!
5. In another terminal, repeat steps 1 to 4 and start the admin panel with `python -m uvicorn ballsdex.core.admin:_app`