**Please use every number only once, they are supposed to be unique ids!**

# 🐞 Unsolved Bugs

| No. | Name | Description | Solution? |
|-----|------|------------|-----------|
| 2 | Hand script throws NullReferenceException | HandPrefab is not set, needs more testing | // |
| 3 | Cuffline funktioniert absolut nicht | Fliegt herum, Schnur geht nicht, schlechte physic simulation| rework completely |
| 4 | Syringe fills up with water/food in PEG Nahrung even after just depositing it into the "Sonde" | Fills again immediately after deposit | Investigate state reset logic |

| 10 | 

# 🔧 In work Bugs

| No. | Name | Description | Solution? |
|-----|------|------------|-----------|
| 9 | Klipp at the arm is static (no anim) | Animation doesn't trigger at all | look at triggers |
|  |  |  |  |

# ✅ Solved Bugs

| No. | Name | Description | Solution |
|-----|------|------------|----------|
| 1 | Syringe doesn't respawn after falling behind cabinet | If the syringe falls behind the cabinet, it doesn't respawn | Add a respawn item button and/or a respawn hitbox |
| 5 | Syringe is not working | Animation does not trigger correctly | Fix animation link problem |
| 6 | NullPointerException upon filling syringe with air in testroma | When the user tries to fill the syringe while not aiming at a pullable substance, a NullPointerException is thrown | Catch exception |
| 7 | Pointer sticking to buttons | The user hovers over a button and the pointer emitted from the hand sticks to the button | Fixed |
| 8 | Syringe grows in size in Task 1 after each use at the "sonde" | Possible wrongful rescaling of the syringe | Reset scale in code/animation |

