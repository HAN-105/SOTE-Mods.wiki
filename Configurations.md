**The following settings can be adjusted to optimize playability and/or performance.**

Go to your settings file  Look under C:\user\USER\My Documents\My Games\Ironclad Games\Sins Rebellion\Setting and open rebellion.user in Notepad or Notepad++ (notepad++ makes this a LOT easier)

Find the line <br>
`MaxEmpireWindowStackSize`

This controls the max number of ships etc that are in each icon stack when they are stacked in the empire tree. you can raise this (default is 10) to a higher number. max recommended is 99, I personally use 1000.

---

These lines below control the maximum number of various particle effects that can exist at any one time (individual particles)

This can be raised or lowered depending on your preference. remember that raising this will likely slow your machine down and reduce performance if your PC is not up to the task of rendering that much graphics at the same time.

`MaxParticleCount 6000`<br>
`MaxParticleSimulationsCount 2000`<br>
`MaxAsteroidCount 10000`<br>
`MaxDustCloudParticleCount 5000`<br>

---

For people, who have been experienced with crashing. This might fix your issue: [Download Here](https://github.com/HAN-105/SOTE-Mods/blob/master/Large%20Adress%20Aware%20Fix.zip)<br>

This is the Large Address Aware Tool, which can allow Sins of a solar empire to run with more than 2GB Ram, Due to STA3 being larger than most other sins mods and the high quality textures and models this needs to be set correctly. Just set the game .exe file when you opened the program