# Hyphlow 0.5.3 -> 0.6.x

Most projects will migrate smoothly, but there are a few steps you should follow to ensure everything updates correctly.

## 1. Back Up Your Project
Before upgrading any logic engine, always create a backup or a new branch.

## 2. Update Required Dependencies
Hyphlow 0.6.x depends on updated shared libraries.

- Update [AtMycelia Common Lib](https://github.com/Atelier-Mycelia/CommonLib)
  - First remove the one you have installed, then update to the latest as per that repo's instructions.
- Install [HyphaTween](https://github.com/Atelier-Mycelia/HyphaTween)
  - It is now a separate package and a dependency of Hyphlow.

## 3. Open Your Flowchart Scenes & Prefabs
This step triggers Hyphlow’s automatic migration. When you open scenes or prefabs containing Flowcharts, Hyphlow will migrate stuff like the following:

- Block‑management and Block‑execution
- Legacy variables -> new format
- Old Call Blocks so they use the new BlockReference structure

## 4. Check for Null Variable References
After migration, some Commands may have lost variable assignments (especially if they referenced deprecated variable types or serialized Blocks).

Scan your Flowcharts for:
- Missing variable references
- Commands that show warnings in the Inspector
- Any Commands that didn’t fully migrate

## 5. Test Your Game Thoroughly
Focus on:
- Call Blocks
- Variables that were previously legacy ones
- Custom Commands
- Input‑driven sequences (especially if using the new Wait For Input command)

## 6. Report Any Issues
If you encounter any bugs, please report them on either the [Issues page](https://github.com/Atelier-Mycelia/Hyphlow/issues) or the [Itch.io Discussion Board.](https://ateliermycelia.itch.io/hyphlow-alchemic-logic-engine/community)

# Ver 0.6.1 -> 0.6.2
- Uninstall the former version
- Delete everything under Resources said version generated
- Reinstall through the same process as before
