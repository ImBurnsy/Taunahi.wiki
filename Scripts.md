# This page outlines how to use the different scripts that are part of Taunahi.

* [Farming 🌾](#Farming)
* [Combat ⚔️](#Combat)
* Fishing
* Foraging
* Builders
* Pests & Visitors

---
# Farming
In most cases, once you've set a rewarp point, starting farming scripts is as simple as clicking "start."

### Rewarping
Rewarping allows the script to remember the end of your farm. Once it reaches this point, the script will stop, execute `/warp garden`, and return to the spawn point, which should be the beginning of your farm.
1. Go to the start of your farm, and do `/setspawn`.
![image](https://github.com/user-attachments/assets/c0b5a0c2-7adc-422a-a846-9d57a4430e96)
2. Go to the end of your farm.
![image](https://github.com/user-attachments/assets/66841b16-24ab-44f8-b2ef-b83b0ecebb7a)
3. Navigate to `/taunahi` -> Rewarper, click the **+** symbol to add your current location as a rewarp point, and rename it if desired.
![image](https://github.com/user-attachments/assets/01d8aa2b-b56b-4315-9f5e-f67b7f69adac)

### Auto-Direction
Auto-Direction automatically adjusts your yaw and pitch to align with the optimal direction for your farm design. By default, Taunahi should be able to determine this for you without configuration.

If it doesn’t, go to **/taunahi** -> Auto-Direction and click **+** to add a custom configuration for a specific script. You should never need to disable **Humanize Rotations**, as it improves safety. Disabling it may reduce the script's security.

### Movement Direction
In most farming scripts (e.g., S-Shape or Vertical designs), there is no setting to manually adjust your starting direction. Taunahi automatically determines this to optimize movement between rows and to support certain Hydra functionality.

If the script is not moving in the correct direction, follow these troubleshooting steps:
1. Ensure your farm is built correctly, without missing blocks or obstacles like stray melons. The most common issue is row endings are not consistent or have holes.
2. Make sure you have a rewarp point at the end of your farm.
3. If your farm has complex row endings, such as variations in Y elevation, enable **Allow Irregular Corners**. This simplifies corner detection but may reduce the accuracy of the Auto-Direction feature.
4. If issues persist, create a ticket on Discord and share a screenshot or clip of your farm for further assistance.

### FAQ

* **Invalid Spawn:**
    * Sometimes you may receive a false Hydra message stating your spawn is invalid. To fix this, resync your spawn point with Taunahi by redoing /setspawn. If this doesn’t resolve the issue, you might be experiencing a mod conflict.

* **Farming Interruptions:** 
    * False Hydra messages about Farming Interruptions occur when the script can't proceed as expected, often due to user error. The most common cause is an issue with Movement Direction, explained in the section above.

* **Unable to hit/move:** 
    * If the script looks at crops but doesn't break them, you may need a mod that extends crop hitboxes. Installing Patcher is recommended, as it includes useful features and performance enhancements.

    * If the script is unable to move, a mod conflict is likely. For example, SkyHanni has a feature called Custom Keybinds that can interfere with Taunahi’s ability to hold down keys. Disable this feature to resolve the conflict.

---

# Combat

### Slayers

* **Autoslayer:**
    * If you don’t have the server's Autoslayer feature, you can enable the **Autoslayer** setting to automatically use the **Maddox Batphone** to start slayer tasks without manual intervention.

* **Tank Bosses:**
    * This feature is currently designed for Revenant T5 bosses. By default, the script uses positioning to avoid TNT and lightning attacks, although this method may be slightly less efficient and the movement less smooth compared to standard autokilling. If your gear allows you to tank the TNT and still kill the boss efficiently, you can enable the "Tank Bosses" setting, which prioritizes speed and disregards avoidance tactics.

### Auto-Heal
Auto-heal is available for all melee combat scripts. It periodically checks your health, and if it falls below a set threshold, it will pause attacking to quickly restore health. This works best with a **Hyperion**, though more affordable alternatives like the Wand of Atonement or Florid can also be used.

### Presume 1-Tap
This setting assumes that all enemies (excluding special mobs like slayer bosses) can be killed in a single hit. Enabling it will increase your kills per hour, as the script won't wait for confirmation of the kill before moving to the next target.

### Ghost
The Ghost script is straightforward, with the main setting being the area you choose to target. The default is the Main Area, but if it's too crowded, you may want to adjust the setting.

| Area | Description | Normalized Killing Rate |
| --- | --- | --- |
| Main Area | A small open area with the highest concentration of ghosts. | 100% |
| Secondary Area | Located on the opposite side of the mist, without bad mobs being selected. | 93% |
| Secondary Area (Extended) | The Secondary Area with an extended section that adds more mobs. | 89% |
| Entire Mist | The entire mist area. | 91% |

### Zealot (Melee)
Like the Ghost script, the only main setting is the area you want to farm zealots in.

| Area | Description | Normalized Killing Rate | Normalized XP Rate |
| --- | --- | --- | --- |
| Main | The nest area with easier-to-kill zealots, requiring less gear. The flat terrain is also helpful. | ~100% | ~75%
| Bruiser One | The upper level of the two Bruiser zones. | ~75% | ~100% |
| Bruiser Two | The lower level of the Bruiser zones, with a higher concentration of bruisers. | ~75% | ~100% |

Note that the Bruiser areas can often become overcrowded.

### Zealot (Ranged)
The Ranged Zealot script uses a ranged weapon to kill zealots from elevated positions in the nest. While ranged combat allows for targeting enemies from a distance, melee is generally preferred due to access to the Bruiser areas, which provide significantly higher XP per hour. Additionally, melee helps you blend in better, which can be important for safety.

### FAQ
* **It doesn't attack the boss:**
    * If you are using a nickname, the script may not recognize the boss as yours.
* **Script telling me to have Etherwarp:**
    * Some scripts rely on Ether Transmission to move to specific locations. If you start the script outside the designated area and do not have a tool with Etherwarp ability, the script may automatically stop.

---
