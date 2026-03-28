# FTBQuests Tips

- **Quest Shapes**: Avoid using the "Gear" shape (⚙️) as it's reserved for quests about custom E2EE mechanics.
- **Escaping**: Use `%%` to display a literal percent sign. A single `%` causes a `Format Error`.
- **Localization**: Use AI to translate all quest text into all supported languages.
- **SNBT File Shuffling**: FTBQuests shuffles some fields in `.snbt` files upon world re-entry. Always revert these changes and do not commit them.
- **Reward Table Deletion**: Deleting Reward Tables will shift the list and overwrite indices of all subsequent 'Choose Rewards'. Proceed with caution.
- **Nested Localization**: Quest text can contain recursively nested localization keys (e.g. `{a.b.d}`), which developers call "whiskers".
