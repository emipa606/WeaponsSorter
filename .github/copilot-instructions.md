# GitHub Copilot Instructions for WeaponsSorter Mod

## Mod Overview and Purpose

The **WeaponsSorter** mod is designed to enhance the management and organization of weapons in the game RimWorld. It provides users with the ability to sort weapons based on various properties, making it easier to navigate and manage their arsenal.

## Key Features and Systems

### Sorting Options
- **Tech-Level**: Sort weapons by their technological advancement level.
- **Mod-Name**: Sort weapons by the name of the mod they belong to.
- **Weapon-Tag**: Sort weapons by any custom tags assigned to them.
- **Grenades Subcategory**: Organize grenades separately for easy identification.
- **Ranged Subcategory**: Group ranged weapons together.
- **Melee Subcategory**: Group melee weapons together.

### Compatibility
- Works with all weapons, both vanilla and modded.
- Safe to add or remove from saves.
- Verified to work with CE (Community Edition) of RimWorld.

### Translations
- **Russian**: By Reiquard
- **Chinese**: By HawnHan
- **French**: By qux
- **Korean**: By isty2e

## Coding Patterns and Conventions

### C# Files
The mod primarily consists of three C# files, each playing a specific role in the sorting functionality:

1. **WeaponsSorterSettings.cs**
   - **Type**: `WeaponsSorterSettings`
   - **Member**: `ExposeData`
   - **Purpose**: Handles the saving and loading of settings.

2. **WeaponsSorterMod.cs**
   - **Type**: `WeaponsSorterMod`
   - **Members**: `DoSettingsWindowContents`, `SettingsCategory`, `WeaponsSorterMod`, `WriteSettings`
   - **Purpose**: Manages the mod's settings and user interface.

3. **WeaponsSorter.cs**
   - **Type**: `NextSortOption`, `WeaponsSorter`
   - **Members**: `addWeaponToCategory`, `sortByAmmo`, `sortByMod`, `sortByTag`, `sortByTech`, `SortWeapons`, `updateTags`, `WeaponsSorter`
   - **Purpose**: Implements the logic for sorting weapons based on different criteria.

### XML Integration
The mod includes one XML file that defines the structure of weapon categories:

- **ThingCategories.xml**
  - **Def**: `ThingCategoryDef`
  - **Purpose**: Defines the categories for organizing weapons.

## Harmony Patching

The mod uses Harmony patching to integrate seamlessly with RimWorld's existing systems. Harmony allows for the modification of game behavior without altering the original codebase. The patches in this mod primarily involve:

- Modifying the way weapons are displayed and categorized in the game.
- Enhancing the settings menu to include sorting options.

## Suggestions for Copilot

To maximize the effectiveness of GitHub Copilot in developing the **WeaponsSorter** mod, consider the following suggestions:

1. **Code Snippets**:
   - Provide code snippets for common sorting algorithms and Harmony patches.
   - Include examples of XML definitions for weapon categories.

2. **Documentation**:
   - Document the purpose and usage of each C# class and member.
   - Explain how the XML file integrates with the game's data structures.

3. **Examples**:
   - Offer examples of how to add new sorting options or integrate with additional mods.
   - Demonstrate best practices for handling settings and user preferences.

4. **Debugging Tips**:
   - Provide tips for debugging Harmony patches and XML configurations.
   - Suggest strategies for ensuring compatibility with different versions of RimWorld.

By following these guidelines, GitHub Copilot can assist developers in efficiently creating and maintaining the **WeaponsSorter** mod, ensuring a smooth and organized experience for players.

---

This .github/copilot-instructions.md file provides a comprehensive guide for using GitHub Copilot in the development of the WeaponsSorter mod, covering key aspects such as mod overview, features, coding patterns, XML integration, Harmony patching, and suggestions for Copilot.

## Project Solution Guidelines
- Relevant mod XML files are included as Solution Items under the solution folder named XML, these can be read and modified from within the solution.
- Use these in-solution XML files as the primary files for reference and modification.
- The `.github/copilot-instructions.md` file is included in the solution under the `.github` solution folder, so it should be read/modified from within the solution instead of using paths outside the solution. Update this file once only, as it and the parent-path solution reference point to the same file in this workspace.
- When making functional changes in this mod, ensure the documented features stay in sync with implementation; use the in-solution `.github` copy as the primary file.
- In the solution is also a project called Assembly-CSharp, containing a read-only version of the decompiled game source, for reference and debugging purposes.
- For any new documentation, update this copilot-instructions.md file rather than creating separate documentation files.


## Hard rules (must follow)
- Do NOT run commands that modify the repo (no git commit, git apply, dotnet format) unless explicitly asked.
- Prefer minimal reads: read only the smallest code region needed (around the suspicious lines).
- When mentioning SonarQube issues, automatically use the SonarQube MCP service to fetch and address issues instead of making inferred fixes without querying SonarQube first.
- When mentioning the rimworld log, automatically use the Rimworld MCP service to fetch the log.

