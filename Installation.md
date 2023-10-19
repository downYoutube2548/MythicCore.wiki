# Installation
Follow these steps to install MythicCore and configure your server:

1. **Register Elements:**

   Register the elemental elements in the `plugins/MythicLibs/elements.yml` file. Here are the elements you should include:
   - PHYSICAL
   - GEO
   - ELECTRO
   - DENDRO
   - HYDRO
   - PYRO
   - CRYO

2. **Update MMOItems Language Configuration:**

   Add the following entries to the `plugins/MMOItems/language/stats.yml` file to configure MythicCore stats and attributes:
   ```yaml
      ast-gauge-unit: '&3 &7เกจออร่าของธาตุ: &f{value}'
      ast-internal-cooldown: '&3 &7คูลดาวน์การติดออร่าธาตุ: &f{value}'
   
      ast-critical-rate: '&3 &7อัตราคริติคอล: &f{value}%'
      ast-critical-damage: '&3 &7ความแรงคริติคอล: &f{value}%'
   
      ast-ignore-defense: '&r &7มองข้ามพลังป้องกัน: &f{value}%'
      ast-attack-damage-buff: '&r &7พลังโจมตี: &f+{value}'
      ast-attack-damage-buff-percent: '&r &7พลังโจมตี: &f+{value}%'
   
      ast-healing-bonus: '&r &7โบบัสการรักษา: &f{value}%'
      ast-incoming-healing-bonus: '&r &7โบบัสการถูกรักษา: &f{value}%'
   
      ast-elemental-mastery: '&r &7ความชำนาญธาตุ: &f{value}'
   
      ast-physical-resistance: '&r &7ความต้านทานกายภาพ&7: &f+{value}%'
      ast-physical-damage-bonus: '&r &7โบนัสความเสียหายกายภาพ&7: &f+{value}%'
   
      ast-anemo-resistance: '&r &7ความต้านทานธาตุลม&7: &f+{value}%'
      ast-anemo-damage-bonus: '&r &7โบนัสความเสียหายลม&7: &f+{value}%'
   
      ast-geo-resistance: '&r &7ความต้านทานธาตุหิน&7: &f+{value}%'
      ast-geo-damage-bonus: '&r &7โบนัสความเสียหายหิน&7: &f+{value}%'
   
      ast-electro-resistance: '&r &7ความต้านทานธาตุไฟฟ้า&7: &f+{value}%'
      ast-electro-damage-bonus: '&r &7โบนัสความเสียหายไฟฟ้า&7: &f+{value}%'
   
      ast-dendro-resistance: '&r &7ความต้านทานธาตุไม้&7: &f+{value}%'
      ast-dendro-damage-bonus: '&r &7โบนัสความเสียหายไม้&7: &f+{value}%'
   
      ast-hydro-resistance: '&r &7ความต้านทานธาตุน้ำ&7: &f+{value}%'
      ast-hydro-damage-bonus: '&r &7โบนัสความเสียหายน้ำ&7: &f+{value}%'
   
      ast-pyro-resistance: '&r &7ความต้านทานธาตุไฟ&7: &f+{value}%'
      ast-pyro-damage-bonus: '&r &7โบนัสความเสียหายไฟ&7: &f+{value}%'
   
      ast-cryo-resistance: '&r &7ความต้านทานธาตุน้ำแข็ง&7: &f+{value}%'
      ast-cryo-damage-bonus: '&r &7โบนัสความเสียหายน้ำแข็ง&7: &f+{value}%'
   
      ast-all-elemental-resistance: '&r &7เพิ่มความต้านทานทุกธาตุ: &f+{value}%'
      ast-all-elemental-damage-bonus: '&r &7เพิ่มโบนัสความเสียหายทุกธาตุ: &f+{value}%'
   
      ast-sanity-recharge: '&r &7Sanity Recharge: &f{value}'
      ast-shield-strength: '&r &7Shield Strength: &f{value}'
      ast-accuracy: '&r &7Accuracy: &f{value}'
      ast-hidden-accuracy: '&r &7Hidden Accuracy: &f{value}'
      ast-evasion: '&r &7Evasion: &f{value}'
      ast-hidden-evasion: '&r &7Hidden Evasion: &f{value}'
   ```

3. **Define MMOItems Lore Format:**

   Specify the lore format for MMOItems using the stats IDs provided above. You can do this in the `plugins/MMOItems/language/lore-format.yml` file.

4. **Disable Damage Indicators:**

   To prevent conflicts with damage indicators, disable damage indicators in the MythicLibs plugin. Check the MythicLibs configuration to ensure this feature is turned off.

## Additional Notes
- You can customize the provided YAML entries to match your server's preferences. Adjust colors, text, and values as needed.
