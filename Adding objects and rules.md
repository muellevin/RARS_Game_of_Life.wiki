# How to add objects and rules
<br>

## Adding a object
In order to add objects you need to open the ``constants_and_settings.asm`` file.

Ther you will see in line 28 ``.eqv MAX_OBJECT 2`` increase it by the number of your added objects.

Now to make your own object go to the bottom of the file. Here you should see the example for the ``glider`` and the ``smiley``.

Please make there your own label of your object.
The first .word directive is divided in 2 times 16 Bit. This is needed to correctly draw the object. The first 16 Bit segment is the height and the second 16 Bit segment is the widht of your object in <b>cells</b>.
On the example of the glider your sie would be 3x3 cells which would be 0x00030003 in hex. You can ignore the leading zeros but i like it to see them.

Now it goes to a more complicated representation. Unfortunaly you can not write binary in rars, so you need them to be converted in hex or integers. I prefer hex.
![glider from the internet](https://www.researchgate.net/profile/Brandon-Dehart/publication/266469404/figure/fig19/AS:661022155235328@1534611371923/A-moving-pattern-of-cell-states-known-as-a-glider-in-John-Conways-Game-of-Life.png)

Above you can see the glider with his transitions. To transform the t0 state to the draw function, you simply write the Bit status of those 9 cells.

This would like this: *001|101|011* anyway you are saving it to a 32 Bit, so you need to fill anything after your object with 0. After that you have 00110101100000000000000000000000. You can simply convert that to a hexadecimal value which will result in 35800000h.

If you have more than 32 cells to draw you will need another ``.word`` to display your object. So you need to divide your object so it can e stored in 32 word directives. I did not wrote that all to the smiley which needed 72 + 24x0 Bits because i was very lazy there.

Now you finished configuring this file.
<br>

So now in order to be able to draw it open the ``user_question.asm`` file. I have all user questions in there so it got quite huge...

Somewhere at line 360 the questioning for objects is set. There you will see
```
li t0, x
beq a0, t0, glider_object
```

and

```
glider_object:
	la a3, glider			# load adress of object to print
	j finished_question_object
```

Copy them and replace the ``glider`` with your object name. And do not forget to change the value at ``li t0, x`` with your object number.

After that your object can now be printed.
<br>

## Adding a rule
In order to add rules you need to open the ``constants_and_settings.asm`` file.

Ther you will see in line 26 ``.eqv MAX_RULE 4`` increase it by the number of your added rules.

Now open the ``rules.asm`` file.
At line 40 or so you will see jumps of the current implemented rules.
```
li t0, x
beq t0, t1, rule_x
```

Copy the code above and replace ``x`` with your new rule number.

When you are scrolling down you will see the implementations of rule_1 to rule_4. They are a bit shorted in order to make a few less instruction calls. You can as well programm the rules naiv like i did in the tests for the rules.

In this wiki i will explain how and why i implemented the rule_1 in that way i did.
```
# normal conways
rule_1:
# a1 x pos of cell
# a2 y pos of cell
# input a4 with number of living neighboors
# return a4 if status bit is set
# Those input values are already set so you do not need to think about them.

	addi sp, sp, -8     # we need to make sure we do not mess up with the registers, so we are saving them and restore them later
	sw t0, 0(sp)
	sw ra, 4(sp)

        # the get_pixel function call use the a1 and a2 registers for the coordinates of the current cell.
        # Officially i would need to save a1 and a2 before calling this function and restore it afterwards,
        # but the get_pixel function does not change the values.
        # And the get_pixel function should not be needed to change in future so i am saving me some instructions.
	jal ra, get_pixel	# return color code in a3 -> current status of cell
    	# Note the color code 0 means the cell is dead. Any other color code means the cell is alive.

	# after that we want ra to be our end of this rule. I did not want to make j back_rule_1 all the time.
	la ra, back_rule_1

	li t0, 2                    # in the normal conway rule a cell with 2 living
                                    # neighboors does not change it state so i am checking it first.
	bne a4, t0, rule_1_3        # When the cell does not have 2 living neighboors the next transition would be at  living neighboors.

	bnez a3, alive_bit          # Here we remember in a3 is the state of the current cell. The bnez instruction checks if the value in a3 is zero.
        # When the value in a3 is not 0 the cell is alive and per definition should stay alive.
	j not_alive_bit               # else would mean the cell is dead and should stay dead

	rule_1_3:
	li t0, 3
	bne a4, t0, not_alive_bit	    # well if it is not 3 it is dead and we are setting the satus bit to dead
	j alive_bit                 # else would mean we need to set the status bit to alive.

        # In not_alive_bit and alive_bit i made a substitution to set a4 to 0 (dead) or 1 (alive).
        # Since i did not wanted to make always an jump and link to the back rule i loaded the back_rule_1 adress in ra.
        # After calling not_alive_bit or alive_bit with ret i will jump to the adress in ra -> to back_rule_1
	back_rule_1:
	lw t0, 0(sp)
	lw ra, 4(sp)
	addi sp, sp, 8
	ret
```

Well this was the most simplest way of implementing this rule. There might be alot more efficient way to do this. I guess with [godbolt.org](https://godbolt.org/) you could get better functions, but i wanted to do all myself.