# How to use

After you [started]([Start.md](https://github.com/muellevin/RARS_Game_of_Life/wiki/Start)) this project you will be asked a few questions before displaying anything.

First you will be asked abput the cell size. With increasing cell size you will have less cells that are displayed (e.g. cell size 1 on fpgrars -> 76800 cells; cell size 2 -> 19200 cells).

After that you will be asked about which version you are using (rars or fpgrars). This is needed because rars and fpgrars have diffrent display and Keyboard adressees.

On rars you will be questionized about the display size you have. You can see and change them on the already opened ``Bitmap Display``. fprars does not have this option yet.

Now you will be asked which rule you want to use. So far i only added 4 rules:
1. The normal (Conway) rul
2. Anti Conway
3. The Copy world.
4. A rule which will show you an labaryinth structure


After chososing the rule, you will be asked to set a time delay between generations. Since rars is already quiet slow and even fpgrars need some time when choosing cell size 1/2 Pixels you might just set it to 0.

At last you will be asked about the start density (0-100%). The random generator behind this could end up with alot too much or too less living cells but that is what it makes random.

<br><br>

## In game commands

There are a couple of keyboard commands you can use while the programm is running.
Note that on rars you need to use the ``Keyboard and Display MMIO Simulator`` and on fpgrars you need to click on the Display after finishing the initial questions.

#### Commands:

- ``p``: by typing p the game will pause. After that you  still can use others key commands. After pressing ``p`` again the game will continue. Changes might apply after the pause ends.

- ``+`` and ``-`` are used to increase or decrease the time delay till the next generation will be printed. Note: This will only increase or decrease the time by 1 ms.

- ``t``: since the commands above onnly change the time delay by 1 ms you might want a better option. With ``t`` you will be asked to write the new time delay in the terminal.

- ``l``: with ``l`` you can change the game of life rules. The question will be shown in the terminal and you can change it to the rule you want.

- ``b``: for some reasons you might want to have a *black screen* with only dead cells in it (e.g. drawing objects, rules which set cells alive with 0 living neighboors like rule 2).

- ``c``: Some people might dislike the default colour i set. With this command you will be asked about a new colour. Note: The colour must be an <b>integer</b> otherwise the the enviroment will crash.

- ``o``: With ``o`` you can draw some objects. You will be asked where you want to place it. So far i only added 1: ``glider``, 2: a ``smiley``, 3: ``r-Pentomino`` and 4: ``glider gun``.

- ``r``: This resets the whole game and the initianal questions will be asked again. The question about which rars "version" you are using will not be asked again. On rars you still will be questioned about the display size since you might want to change that.

- ``e`` is used to end the programm.