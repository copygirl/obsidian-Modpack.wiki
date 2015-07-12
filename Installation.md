### Set up your Minecraft instance

I'll describe two ways of setting up a modded game here. I recommend using the official Minecraft launcher (I'm calling it the Vanilla launcher) that you use when just playing the game without mods. You can also use [MultiMC](https://multimc.org/), which makes the process of creating and managing instances, as well as downloading Forge easier.

#### Vanilla Launcher

- Download and install Minecraft Forge from [here](http://files.minecraftforge.net/maven/net/minecraftforge/forge/index_1.7.10.html). Grab the latest recommended version for 1.7.10.
- This will install a new profile into the Vanilla Launcher. Start it, select the new "*Forge*" profile and edit it.
- Change the the "*Game Directory*" to `...\.minecraft\obsidian\` (or `/` on non-Windows). Notice the version used is `release 1.7.10-Forge...`. Start the game once to create the folder.
- Now open the folder for the instance, click "*Edit Profile*" and "*Open Game Dir*".

#### MultiMC

- Grab [MultiMC](https://multimc.org/) and set up your account.
- Create a new instance and select Minecraft version 1.7.10.
- Edit the instance and click "*Install Forge*", select the recommended version (the one with the star).
- Open the instance folder, and go into the `minecraft` folder.

### Download the modpack

For our server, we're using a custom tool called [Pack[OP]dater](https://github.com/copygirl/PackOPdater) to handle initial downloading and updating of the modpack. Check the [readme](https://github.com/copygirl/PackOPdater#readme) if you want to know more about it. If you just want the latest full release, you may grab the .zip file from [the website](http://copy.mcft.net/mc/obsidian-modpack/). Otherwise:

- Download the latest version of the [Pack[OP]dater](https://github.com/copygirl/PackOPdater/releases), put it into the folder and run it.
- When asked to enter the "*GitHub Repository*", enter `copygirl/obsidian-Modpack`.
- If you want to play on our server, select branch `server` (not `master`) and any optional mods.

And if you want to join us on our server, just let me know somehow and I'll whitelist you and send you the information. Note that we're using Mumble and the positional audio enabling mod MumbleLink for communicating on the server. You don't have to use it, but it would be cool! Check [the thread](http://www.minecraftforum.net/forums/x/1272675) for how to set it up properly, and don't miss out on the "*Advanced Mumble Configuration*".