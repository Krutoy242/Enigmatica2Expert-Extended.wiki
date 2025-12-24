# Development Environment

To develop E2EE with ease, I use a variety of tools, mods, and configurations.

For the best experience, I recommend using [VSCode](https://code.visualstudio.com/) as your IDE.

## VSCode Extensions

- [ZenScript IntelliSense](https://marketplace.visualstudio.com/items?itemName=raylras.zenscript-intelli-sense): ⚠️ Important for editing `.zs` files.  
  ![ZenScript IntelliSense](https://i.imgur.com/bqNfIbK.png)

- [Highlight](https://marketplace.visualstudio.com/items?itemName=fabiospampinato.vscode-highlight): Configured to use Minecraft formatting in `.zs` and `.lang` files.  
  ![Highlight](https://i.imgur.com/XYfmlwT.png)

- [Edit CSV](https://marketplace.visualstudio.com/items?itemName=janisdd.vscode-edit-csv): Handy for working with Tellme output and custom TConstruct stat tables.  
  ![Edit CSV](https://i.imgur.com/essCAKg.png)

- [snbt](https://marketplace.visualstudio.com/items?itemName=Tnze.snbt): Useful for opening and editing FTBQuest files.  
  ![snbt](https://i.imgur.com/jeV7iGQ.png)

- [Surround](https://marketplace.visualstudio.com/items?itemName=yatki.vscode-surround): Preconfigured for Minecraft formatting.  
  ![Surround](https://i.imgur.com/aQigQrW.png)

- [Convert To ASCII Art](https://marketplace.visualstudio.com/items?itemName=BitBelt.converttoasciiart): Used in some comment blocks.  
  ![Convert To ASCII Art](https://i.imgur.com/gqLZlSK.png)

- [Sort Lines](https://marketplace.visualstudio.com/items?itemName=Tyriar.sort-lines): Always sort your item lists in configs and scripts!

- [Minecraft Lang Colorizer](https://marketplace.visualstudio.com/items?itemName=zz5840.minecraft-lang-colorizer): Colorizes Minecraft `.lang` files.

- [Java CFR Decompiler](https://marketplace.visualstudio.com/items?itemName=perennialinnocence.java-cfr-decompiler): Useful for decompiling Bansoukou `.class` files.

- [NBT Viewer](https://marketplace.visualstudio.com/items?itemName=Misodee.vscode-nbt): Useful for editing world saves.

## Mods

Recommended mods to install for ease of development:

| Icon | Summary |
| ---- | ------- |
| ![ZenRecipeReload](https://media.forgecdn.net/avatars/thumbnails/875/257/30/30/638297518410895292.png) | [**ZenRecipeReload**](https://www.curseforge.com/minecraft/mc-mods/zenrecipereload)<br>Reload recipes for CraftTweaker 1.12.2. ⚠️ Important for `.zs` files editing. |
| ![ProbeZS](https://i.imgur.com/tBzKEW2.png) | [**ProbeZS**](https://github.com/friendlyhj/ProbeZS)<br>Satellite for ZenScript IntelliSense. |
| ![TellMe](https://media.forgecdn.net/avatars/thumbnails/12/512/30/30/635530490575584180.png) | [**TellMe**](https://www.curseforge.com/minecraft/mc-mods/tellme)<br>Outputs registry dumps and other information about the game. |

## Git Filters

This repository uses Git filters to standardize configuration files. To enable them, run the `git config` commands found in the comments of the `.gitattributes` file. This only needs to be done once after cloning.

## .gitignore

**TL/DR**: Use `git add -f ...` to add files in `resources/contenttweaker` dir.

All files in `resources/contenttweaker/` `blockstates/` and `models/` directories are ignored by default. This allowing to prevent flooding .git history with default .json files that ContentTweaker generating themselves. But sometimes you need to manually edit state or model of the block, which required `--forced` flag.
<!--
Command to show all files presented in history but ignored:
> git ls-files --ignored --cached --exclude-standard

Command to concat all files in directory (useful for AI):
› find scripts/do -name '*.zs' -print0 | xargs -0 -I {} sh -c 'echo "--- {} ---"; cat "{}"'

Command to show all commits that changing same files:
› git log --oneline abc123..HEAD -- $(git diff-tree --no-commit-id --name-only -r abc123)

Command to optimize all the .png files:
› ./pngquant.exe 128 resources/**/*.png --skip-if-larger --ext .png --strip --verbose --force
› ./oxipng.exe resources/**/*.png --alpha --strip all

-->

<!--

VSCode extension:

Add this object to `%USERPROFILE%\.vscode\extensions\raylras.zenscript-intelli-sense-0.29.1\language\ZenScript.tmLanguage.json`

repository/string/patterns

{
  "name": "string.template.zs",
  "begin": "`",
  "beginCaptures": {
    "0": {
      "name": "punctuation.definition.string.begin.zs"
    }
  },
  "end": "`",
  "endCaptures": {
    "0": {
      "name": "punctuation.definition.string.end.zs"
    }
  },
  "patterns": [
    {
      "name": "expression.interpolated.zs",
      "begin": "\\${",
      "beginCaptures": {
        "0": {
          "name": "punctuation.definition.template-expression.begin.zs"
        }
      },
      "end": "}",
      "endCaptures": {
        "0": {
          "name": "punctuation.definition.template-expression.end.zs"
        }
      },
      "patterns": [
        {
          "include": "#expressions"
        }
      ]
    },
    {
      "include": "#string-character-escape"
    }
  ]
}

-->
