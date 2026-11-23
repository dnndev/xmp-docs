---
title: Translating the Control Panel
---
# Translating the Control Panel

XMod Pro's admin screens can be shown in your site's other languages. The text comes from standard DNN resource files (`.resx`), so you translate XMod Pro the same way you translate any other DNN module, using DNN's built-in editor or by adding a file. Nothing has to be installed.

XMod Pro ships in English only. You (or a translator you work with) provide the translations.

::: tip Translating your forms and views is a different topic
This page is about XMod Pro's own screens: the Control Panel and the module settings pages. To translate the labels and content of the **forms and views you build**, see [Localization](./localization.md).
:::

## What can be translated

| Screen | Resource file |
|--------|---------------|
| Control Panel | `ControlPanel.ascx.resx` |
| Module settings for a view module | `XMPSettings.ascx.resx` |
| Module settings for a form module | `XMPFormViewSettings.ascx.resx` |

All three live in `/DesktopModules/XModPro/App_LocalResources/`.

::: info Control Panel coverage is growing
In version 5.0 the two module settings pages are translatable (the short `e.g. [[Title]]` examples inside empty boxes stay as written, since they show XMod Pro syntax). In the Control Panel, the Explorer (its category tabs and the **New** menu) is translatable now; the rest of the Control Panel will become translatable in upcoming releases. Text that has not been converted yet stays in English.
:::

## Before you start: enable the language

The admin screens follow the language DNN has chosen for the page, so the language must be enabled on your site:

1. Open the Persona Bar and go to **Settings** > **Site Settings** > **Languages**.
2. Click **+ Add New Language**, choose the language (the list shows each language in its own name, for example *Deutsch (Deutschland)*), and click **Save**.

You don't need to install a language pack, and you don't need to turn on content localization.

## Option 1: Translate in DNN's editor

1. In **Settings** > **Site Settings** > **Languages**, click the translate icon on your language's row. DNN opens **Translate Resource Files**.
2. Choose a **Mode**:
   - **Global** translates for every site in this DNN installation.
   - **Site** translates for the current site only, overriding Global.
3. In **Resource File**, browse to **Local Resources** > **DesktopModules** > **XModPro** > **App_LocalResources** and pick the screen you want, for example **ControlPanel.ascx**.
4. For each row, type your translation in **Localized Value**. The **Default Value** column shows the English text.
5. Click **Save Translation**.

## Option 2: Add a resource file

If you'd rather work in a text editor, or you received a file from a translator:

1. Copy the English file, for example `ControlPanel.ascx.resx`.
2. Name the copy with your language's code before `.resx`: `ControlPanel.ascx.de-DE.resx` for German (Germany), `ControlPanel.ascx.fr-FR.resx` for French (France), and so on.
3. Translate the text inside each `<value>` tag. Leave the `name` attributes exactly as they are.
4. Save the file in the same `App_LocalResources` folder.

```xml
<data name="Explorer.Category.Forms.Text" xml:space="preserve">
  <value>Formulare</value>
</data>
```

Option 1 creates exactly this kind of file for you.

## Tips for translators

* **Keep placeholders.** Text such as `{0}` or `{1}` is replaced with a name or a number when the message is shown, for example `"{0}" must be at least {1}.` Keep every placeholder in your translation. You can move it to wherever it belongs in the sentence.
* **Don't translate XMod Pro syntax.** Tags, tokens and attribute names, such as `[[Module:settingName]]`, must stay exactly as written.
* **Missing translations fall back to English.** You can translate a screen a little at a time; anything you haven't translated yet appears in English.

## Seeing your translation

Switch the page to your language the way your site normally does, for example with DNN's language selector. You can also add `?language=de-DE` (with your language's code) to the address. DNN remembers the language you chose, so use `?language=en-US` to switch back to English.

DNN caches resource files. If a translation doesn't show up, for example after you copied a new file onto the server while the site was running, restart the site (in IIS, recycle the application pool) so DNN reads the files again.

## Upgrades

Your translation files are yours: upgrading XMod Pro replaces only the English files, so your translations stay in place. If a new release adds or renames text, those entries show in English until you translate them. In DNN's editor, turn on **Highlight Pending Translations** to find them.
