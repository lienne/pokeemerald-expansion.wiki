[Branch Link](https://github.com/lienne/pokeemerald-expansion/tree/unbound-quest-icons)

Quest Icons are here!! I implemented quest icon bubbles on top of NPCs for the **Unbound Quest Menu**. It's implemented by setting the NPC's trainer type to TRAINER_TYPE_QUEST_GIVER and setting a quest_id number (matching your quest) in Porymap's custom attributes option. The quest bubble stays on top of the NPC until the quest is complete, but making them go away once the quest is started should be a simple change as well. Right now the quest bubble stays even through cutscenes as well.

**Note:** You **must** have implemented the [Unbound Quest Menu](https://github.com/lienne/pokeemerald-expansion/wiki/Unbound-Quest-Menu) first.

![questicon](https://github.com/user-attachments/assets/2825f746-4c5d-4e06-8851-f188c1596c20)

### Pull Instructions

With a clean working directory, run the following commands:

```
git remote add belle https://github.com/lienne/pokeemerald-expansion.git
git pull belle unbound-quest-icons
```

Fix any merge conflicts and commit the merge.
For any questions about merge conflicts, please ask in the RHH or Team Aqua servers in their respective romhacking-help channels.
For any bugs within this code, please feel free to @ me at @heymissbelle.