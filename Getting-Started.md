# Bot Setup

Whether you're self-hosting or using the hosted version of Curse Updates
after inviting the bot to your server of choice the setup process is the same.

> [!IMPORTANT]
> As obvious as it might seem, make sure the bot has the required permissions to send announcements messages in the the designated channel.
> This is a frequent oversight that can be difficult to spot once you're thinking about all the other steps.

## Schedule Setup
You'll now be using the [`/schedule`](#) command to add the projects you're interested in to the bot's scheduled check that happens once every 15 minutes.

> [!WARNING]
> At the moment a command to search a project on CF via keywords doesn't exist so you'll have to use CurseForge's website / app to look up projects to add to the bot schedule.

Obtain the ID of the project you want to add to the bot schedule: this is shown on the Curseforge page on the sidebar on the right, both on the new and legacy websites.

<details>
<summary>
Examples
</summary>

#### Legacy Website [legacy.curseforge.com]
![project id on legacy website](./img/project-id_legacy.curseforge.com.png)

#### New Website [www.curseforge.com]
![project id on new website](./img/project-id_www.curseforge.com.png)
</details>


Now run the command `/schedule add <project_id>` replacing the last argument with the id found on the website.
The bot should respond with a message with the project slug saying it was added to the schedule (you can cross-check the project slug on the CF url of your project).
You can now do the same for all the projects you want to be announcing updates of.

At any point you can always run the command `/schedule show` to receive a list of all the projects that were previously added.

If you made a mistake and/or want to remove a certain project from the schedule just run `/schedule remove <project_id>`

For more information on the `/schedule` commands you can run `/help schedule` or read the related [wiki page](#).

## Announcement Configurations Setup