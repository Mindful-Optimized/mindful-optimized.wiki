Minimum and maximum (`-xms` and `-xmx`) memory should be set to the same value, as explained [here](https://dzone.com/articles/benefits-of-setting-initial-and-maximum-memory-siz)

One exception: if you are on a low-memory system, and Minecraft takes up almost all your RAM, set your minimum memory below your maximum memory to conserve as much as possible.

Sizes are set in megabytes (`-Xms4096M`) or gigabytes (`-Xmx8G`)

Allocating too much memory can break or just slow Minecraft down, even if you have plenty to spare. Allocating too little can also slow down or break the game. Keep a close eye on the Windows Task Manager (or your DE's system monitor) as Minecraft is running, and allocate only as much as it needs (which is usually less than 8G). 4GB of ram allocated should be more than enough.

# Modrinth Launcher
1. From the Modrinth Launcher, select the **Settings button** on the bottom left.

![Modrinth Settings Button](https://cdn.discordapp.com/attachments/938321833487376394/1152711889973952623/Modrinth_Settings.png)

2. Scroll down til you see **Java memory**, drag the slider, or input the desired amount.

![](https://cdn.discordapp.com/attachments/938321833487376394/1152712715555586108/Modrinth_Java_Memory.png)

# CurseForge Launcher
1. From the CurseForge Launcher, select the Settings button at the bottom left.

![](https://cdn.discordapp.com/attachments/938321833487376394/1152714157741842593/image.png)

2. Select Minecraft under the **Game Specific** category on the left pane.

![](https://cdn.discordapp.com/attachments/938321833487376394/1152714213815505057/image.png)

3. Scroll down until you find **Java Settings**. Under **Allocated Memory**, adjust to slider to your preferred RAM amount.

![](https://cdn.discordapp.com/attachments/938321833487376394/1152714318777946122/image.png)

# Prism Launcher/MultiMC
1. From the Prism Launcher, select the Settings button at the top.

![](https://cdn.discordapp.com/attachments/938321833487376394/1152715098020921497/image.png)

2. Select **Java** on the left pane.

![](https://cdn.discordapp.com/attachments/938321833487376394/1152715209803321364/image.png)

3. Next to **Maximum memory allocation:**, adjust input the desired amount.

![](https://cdn.discordapp.com/attachments/938321833487376394/1152715480096854177/image.png)

# Minecraft Launcher
1. From the Minecraft Launcher, select the **Installations button** on the top.

![Installations Button](https://cdn.discordapp.com/attachments/938321833487376394/1152720478742511656/image.png)

2. Select the profile you’d like to edit.

![](https://cdn.discordapp.com/attachments/938321833487376394/1152721759662002237/image.png)

3. Select **More Options** dropdown.

![](https://cdn.discordapp.com/attachments/938321833487376394/1152721995956490290/image.png)

4. Under **JVM arguments** look for `-Xmx1G` (could also be `-Xmx2G`) and set the number to the desired amount (`-Xmx4G` should be enough)

![](https://cdn.discordapp.com/attachments/938321833487376394/1152723423345266759/image.png)