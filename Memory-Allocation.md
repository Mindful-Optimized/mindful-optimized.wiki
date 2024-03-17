Minimum and maximum (`-xms` and `-xmx`) memory should be set to the same value, as explained [here](https://dzone.com/articles/benefits-of-setting-initial-and-maximum-memory-siz)

One exception: if you are on a low-memory system, and Minecraft takes up almost all your RAM, set your minimum memory below your maximum memory to conserve as much as possible.

Sizes are set in megabytes (`-Xms4096M`) or gigabytes (`-Xmx8G`)

Allocating too much memory can break or just slow Minecraft down, even if you have plenty to spare. Allocating too little can also slow down or break the game. Keep a close eye on the Windows Task Manager (or your DE's system monitor) as Minecraft is running, and allocate only as much as it needs (which is usually less than 8G). 4GB of ram allocated should be more than enough.

# Modrinth Launcher
1. From the Modrinth Launcher, select the **Settings button** on the bottom left.

![Modrinth_Settings_Button](https://github.com/Mindful-Optimized/mindful-optimized/assets/30170747/10febfd4-9a48-40bc-9e42-84929d32f03a)

2. Scroll down til you see **Java memory**, drag the slider, or input the desired amount.

![Modrinth_Java_Memory](https://github.com/Mindful-Optimized/mindful-optimized/assets/30170747/f62bd9db-e16a-48a6-8217-b5e5c3e61127)


# Prism Launcher
1. From the Prism Launcher, select the Settings button at the top.

![prism_settings](https://github.com/Mindful-Optimized/mindful-optimized/assets/30170747/52185c7e-5993-476d-8683-9719ac739de8)

2. Select **Java** on the left pane.

![prism_java](https://github.com/Mindful-Optimized/mindful-optimized/assets/30170747/9e778ee6-4372-4350-ac46-ae2557d3573e)

3. Next to **Maximum memory allocation:**, adjust input the desired amount.

![prism_memory](https://github.com/Mindful-Optimized/mindful-optimized/assets/30170747/fb184f98-f0e8-46c2-a74f-e18942c9fdf2)

# Minecraft Launcher
1. From the Minecraft Launcher, select the **Installations button** on the top.

![Minecraft_Launcher_Installations_Button](https://github.com/Mindful-Optimized/mindful-optimized/assets/30170747/5d44bc54-2289-49e3-a930-52659784ce5d)

2. Select the profile you’d like to edit.

![MO_Pack_Minecraft_Launcher](https://github.com/Mindful-Optimized/mindful-optimized/assets/30170747/267cdff5-1de0-4875-8a5a-9b55b049ac61)

3. Select **More Options** dropdown.

![Minecraft_Launcher_More_Options](https://github.com/Mindful-Optimized/mindful-optimized/assets/30170747/05b165a0-c122-4889-903e-eab4a1a44643)

4. Under **JVM arguments** look for `-Xmx1G` (could also be `-Xmx2G`) and set the number to the desired amount (`-Xmx4G` should be enough)

![Minecraft_Launcher_JVM_Arguments](https://github.com/Mindful-Optimized/mindful-optimized/assets/30170747/c663b72f-3d65-410b-b9aa-56ad85fac734)