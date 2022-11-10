# Precautions
> Before using it, please note that all the above commands require your op level to be **4**, which means that you cannot use any features of this mod in non-cheat mode worlds! Even if you are the admin of this server, please ask the server owner for permission before using any features of this mod. **The developer and Scandium Studio are not responsible for any problems and disputes.**
## Removed Commands
### /glassinfo
> **This command has been removed**

Check the version of the mod.
## Item acquisition
Generally speaking, the commands for item acquisition in this mod all start with "g".

---
### /gb
`Corresponding vanilla command: /give @p minecraft:barrier 1`

Get a barrier. 

![2022-11-10_15 51 16](https://user-images.githubusercontent.com/110760354/201032418-6b0b59af-dc33-4404-952a-60665ea5bb55.png)

---

### /gcb, /grcb, /gccb
* /gcb: `Corresponding vanilla command: /give @p minecraft:command_block 1`

* /grcb: `Corresponding vanilla command: /give @p minecraft:repeating_command_block 1`

* /gccb: `Corresponding vanilla command: /give @p minecraft:chain_command_block 1`

Get a command block, repeating command block or chain command block.

![2022-11-10_15 58 36](https://user-images.githubusercontent.com/110760354/201033988-452a80ce-0eaa-4946-9b7b-1850cf6e83fc.png)
![2022-11-10_15 59 01](https://user-images.githubusercontent.com/110760354/201034072-251c531c-ff2e-46c8-8c30-d2ab74f1a6e0.png)
![2022-11-10_15 58 23](https://user-images.githubusercontent.com/110760354/201034238-3ae6f7f2-8e1c-4836-8236-7235c22760ec.png)

---

### /gstick
`Corresponding vanilla command: /give @p minecraft:debug_stick 1`

Get a debug stick.

![2022-11-10_16 04 15](https://user-images.githubusercontent.com/110760354/201034902-840e8d82-bb5c-474c-9252-24be7aaf61df.png)

---

### /swordofbasic
`Corresponding vanilla command: /give @s minecraft:diamond_sword{display:{Name:'{"text":"The Sword of Glass","color":"gold"}'},Enchantments:[{id:"sharpness",lvl:5},{id:"unbreaking",lvl:3},{id:"sweeping",lvl:3}]} 1`

Get a diamond sword has unbreaking III, sharpness V, sweeping edge III

![2022-11-10_16 08 37](https://user-images.githubusercontent.com/110760354/201035839-0631b68e-173a-4eee-bed6-e5c24309c8f8.png)

---

### /swordoflooting
`Corresponding vanilla command: /give @s minecraft:diamond_sword{display:{Name:'{"text":"The Sword of Glass+","color":"gold"}'},Enchantments:[{id:"sharpness",lvl:5},{id:"unbreaking",lvl:3},{id:"sweeping",lvl:3},{id:"looting",lvl:3}]} 1`

Get a diamond sword has unbreaking III, sharpness V, sweeping edge III, Looting III

![2022-11-10_16 11 57](https://user-images.githubusercontent.com/110760354/201036407-a7379ab9-a164-4989-93b0-d48cd77a3f77.png)

---

### /swordofsuper
`Corresponding vanilla command: /give @s minecraft:diamond_sword{display:{Name:'{"text":"The Sword of Glass++","color":"gold"}'},Unbreakable:1,Enchantments:[{id:"sharpness",lvl:5},{id:"unbreaking",lvl:3},{id:"sweeping",lvl:3},{id:"looting",lvl:3},{id:"mending",lvl:1}]} 1`

Get a UNBREAKABLE diamond sword has unbreaking III, sharpness V, sweeping edge III, Looting III

![2022-11-10_16 13 10](https://user-images.githubusercontent.com/110760354/201036647-7a6c75bd-472b-43fc-82fb-fa6e97c5c4d4.png)

## Effect Given
Generally speaking, the commands for item acquisition in this mod all start with "ef".

---

### /efh, /efs, /efn
/efh: `Corresponding vanilla command: /effect give @s minecraft:haste 999999 127 true`

/efs: `Corresponding vanilla command: /effect give @s minecraft:strength 999999 256 true`

/efn: `Corresponding vanilla command: /effect give @s minecraft:night_vision 999999 9 true`

Gain time 999999 seconds, level 128 haste effect

Gain time 999999 seconds, level 256 strength effect

Gain time 999999 seconds, level 10 night vision effect

![2022-11-10_16 20 57](https://user-images.githubusercontent.com/110760354/201038311-d2a9a94e-b9e5-42d9-8e8a-05b76b510b50.png)

---

### /superpotion
`Corresponding vanilla command: /give @p minecraft:potion{CustomPotionEffects:[{Id:1,Amplifier:1,Duration:2147483647,ShowParticles:0b},{Id:3,Amplifier:127,Duration:2147483647,ShowParticles:0b},{Id:5,Amplifier:127,Duration:2147483647,ShowParticles:0b},{Id:8,Amplifier:1,Duration:2147483647,ShowParticles:0b},{Id:10,Amplifier:5,Duration:2147483647,ShowParticles:0b},{Id:11,Amplifier:4,Duration:2147483647,ShowParticles:0b},{Id:12,Duration:2147483647,ShowParticles:0b},{Id:13,Duration:2147483647,ShowParticles:0b},{Id:14,Duration:2147483647,ShowParticles:0b},{Id:16,Duration:2147483647,ShowParticles:0b},{Id:29,Duration:2147483647,ShowParticles:0b},{Id:30,Duration:2147483647,ShowParticles:0b}],CustomPotionColor:0,display:{Name:"\"Glass++ Super Good Potion\""}}`

Get a potion which has most of the buff **(Speed, Haste, Strength, Jump Boost, Regeneration, Resistance, Fire Resistance, Water Breathing, Invisibility, Night Vision, Conduit Power, Dolphin's Grace)**

![2022-11-10_16 24 54](https://user-images.githubusercontent.com/110760354/201039125-4f08c5be-3548-415a-90b6-57f79ab4b136.png)

---

### /levitation
`Corresponding vanilla command: /effect give @p levitation 10 9 true`

Gives the player a level 10 levitation effect for 10s

![2022-11-10_16 28 42](https://user-images.githubusercontent.com/110760354/201040145-e6021251-6f9f-4fd2-bbf2-7eb2122ae5e0.png)

---

### /luckon (/luckoff)
`Corresponding vanilla command: attribute @s generic.luck base set 1024`

Set the player's generic.luck to 1024 （Use /luckoff to turn off）

![2022-11-10_16 34 07](https://user-images.githubusercontent.com/110760354/201040973-b60a3de4-ffa5-46de-b937-cd669778a74b.png)

## Other Commands