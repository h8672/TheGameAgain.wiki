#Controls

Here are the default controls for the game.

**Note** 1: If you are looking for complete control manager, check out [Rewired][4] which is purchable in Unity asset store.

## Controller setup for Unity

As the project uses controller and the unity supports it through xbox360 controller, the inputs need to be checked though as they change based on OS according to [Unity wiki][1].

Double check D-Pad and triggers when creating setup.

| Input         | Windows | Mac OS | Linux dist  |
|:-------------:|:-------:|:------:|:-----------:|
| Select	| B 6     | B 10   | B 6         |
| Start		| B 7     | B 9    | B 7         |
| LS x-axis 	| x axis  | x axis | x axis      |
| LS Y-axis 	| y axis  | y axis | y axis      |
| LS press 	| B 8     | B 11   | B 9         |
| RS x-axis 	| A 4     | A 3    | A 4         |
| RS Y-axis 	| A 5     | A 4    | A 5         |
| RS press 	| B 9     | B 12   | B 10        |
| LT 		| A 3 9   | A 5    | A 3         |
| RT 		| A 3 10  | A 6    | A 6         |
| LB 		| B 4     | B 13   | B 4         |
| RB 		| B 5     | B 14   | B 5         |
| D-Pad x-axis 	| A 6     | B 7-8  | A 7 B 11-12 |
| D-Pad y-axis 	| A 7     | B 5-6  | A 8 B 13-14 |
| Button A 	| B 0     | B 16   | B 0         |
| Button B 	| B 1     | B 17   | B 1         |
| Button X 	| B 2     | B 18   | B 2         |
| Button Y 	| B 3     | B 19   | B 3         |

**Note** 1: A means axis, B means button.

**Note** 2: Linux D-Pad on wired uses axis and on wireless uses buttons.

**Note** 3: Triggers need comprehensive testing.
	Normally LT goes -1 to 0, RT goes 0 to 1.
	No mention about linux in Unity documentation.
	Mac trigger starts 0 initially and supports -1 to 1 values, there's weird mention about it.
	Windows has triggers axis with -1 to 1 values.
	Windows has invidual trigger axis for LT and RT with 0 to 1 values.

## Game keys

| Explanation | Controller key | Keyboard & Mouse | Note |
|:-----------:|:-------------- |:---------------- |:---- |
| Movement    | LS axis        | WASD             | Player and menu position transform |
| Camera      | RS axis RT     | QE MB2           | Normally turn and while zoom gain more camera control |
| Crawl       | LS press       | Spacebar         | Toggle |
| Camera lock | RS press       | Tab              | Toggle, forces camera forward |
| Actions     | D-Pad          | MB3 wheel+press  | Switch action sets??? Consumable items??? -> Inventory |
| Run / Sneak | LT (+LB)       | Shift            | Hold, sneaks if crouching, Changes with equip |
| Crouch      | LB             | Ctrl             | Toggle, Changes with equip |
| Camera zoom | RT             | MB2              | Hold |
| Use Equip   | RB             | MB1              | Unequipped: Punch |
| Menu        | Select         | Esc              ||
| Dynamic Use | Start (+Hold)  | F, T, G          | Use (F), Pick (F), Drop (T) or Give (G) |
| Action 1    | A              | 1                | Unequipped: Jump |
| Action 2    | B              | 2                | Unequipped: Roll |
| Action 3    | X              | 3                | Unequipped: Parry / Block / Disarm |
| Action 4    | Y              | 4                | Unequipped: Action (Drink, Equip, Throw, Gesture etc...) |

**NOTE** 0: Default menu actions 1-4 (Accept, Cancel, Dunno, Dunno).

**NOTE** 1: I'm pleased of this setup, spent few hours on this setup... clock is closing 4 AM...

**Note** 2: Mouse wheel switches action set, maybe make it a sensitivity value.

**Note** 3: This setup might not work with all controllers.

**Note** 4: Unity documentation points that you can use projects Input Manager to set keys for different joysticks using ```Input.GetKey("joystick x button y")``` method which will enable people to make their own custom input managers with multiple joysticks (up to 16). There's no straight mention about axis. [source][3]

**Note** 5: (Windows) Right Triggers in windows using axes 9 and 10 mix up if you are making local multiplayer game. Fix for it is to use **axis 3** and check if it goes up(right trigger) or down(left trigger).
**Note** 6: (Windows) Using both triggers at the same time when using axis 3 will return 0 to both of them.

**TODO** Add controller image where you access it to do something. Or use button images [here][2]

**TODO** Add keyboard and mouse image where you access it to do something?

## Button images

Found free button images for various controllers [here][2] and below is the gif where you can check them out. It cycles it through little too fast though...

![Free button images per layout in gif by creator!][gif]


[1]: http://wiki.unity3d.com/index.php?title=Xbox360Controller
[2]: https://opengameart.org/content/free-keyboard-and-controllers-prompts-pack
[3]: https://docs.unity3d.com/Manual/ConventionalGameInput.html
[4]: https://forum.unity.com/threads/rewired-advanced-input-for-unity.270693/

[gif]: http://puu.sh/rWQug/8499064aa8.gif

