# Connection Profiles

Save Connection Profiles to quickly switch between different APIs, models and formatting templates. This is useful when you actively use multiple API connections or need to switch between different configurations without surfing through the menus.

## Accessing Connection Profiles

This feature is enabled by default starting from SillyTavern 1.12.6 or later as a built-in extension, and available in the API Connections menu. If you wish to *disable* it, open the Extensions panel, click on "Manage extensions", locate Connection Profiles in the list, uncheck the "Enabled" checkbox, and then click "Close".

## What is Saved

Connection Profiles store the following selections.

### Common

* [API type, model and the server URL](SillyTavern_Usage_API_Connections_index.md)
* [Secret Key](SillyTavern_Usage_faq.md)
* [Settings preset](SillyTavern_Usage_Common-Settings.md)
* [Start Reply With](SillyTavern_Usage_Prompts_advancedformatting.md) (can be explicitly empty)
* [Custom Stopping Strings](SillyTavern_Usage_Prompts_advancedformatting.md) (can be explicitly empty)
* [Reasoning Formatting](SillyTavern_Usage_Prompts_reasoning.md)
* [Regex preset](SillyTavern_extensions_Regex.md)

### Text Completion APIs

* [System Prompt and its state](SillyTavern_Usage_Prompts_advancedformatting.md)
* [Instruct Mode state and template](SillyTavern_Usage_Prompts_instructmode.md)
* [Context Template](SillyTavern_Usage_Prompts_advancedformatting.md)
* [Tokenizer](SillyTavern_Usage_Prompts_advancedformatting.md)

### Chat Completion APIs

* [Prompt Post-Processing](SillyTavern_Usage_API_Connections_openai.md)
* [Additional Parameters](SillyTavern_Usage_API_Connections_openai.md) (can be explicitly empty)
* Proxy preset
* OpenRouter providers (OpenRouter only)

For the Custom (OpenAI-compatible) source, new profiles save the endpoint, model, key, Prompt Post-Processing and Additional Parameters together. They appear as one **Custom connection** entry in the profile details and in the list of included settings. This also covers [providers added by extensions](SillyTavern_Usage_API_Connections_openai.md).

## Managing Connection Profiles

**Info Note:** Profiles only save the selection in dropdown fields, without knowing anything about the underlying settings. This means that you will lose unsaved changes by switching to a different profile. To prevent this, make sure to update all presets and templates if you don't want to lose ephemeral changes.

* To save a profile, set all the required settings and click the "Create" button. Then review the settings and provide a name for the profile. **A name should be unique.**
* To view the detailed information about a chosen profile, click on the "Information" button. Click again to hide the details.
* Connection Profile settings are saved into `settings.json` without altering the associated profile save file until you press the "Update" button. This means that if you setup a profile, but then switch to a different one without updating, you will lose all of your previous changes.
* To restore the changed selections from a saved profile, click the "Reload" button.
* If a setting of a profile can't be applied, an error is shown and the previous connection is restored.
* To delete a profile, click the "Delete" button and confirm the deletion. **This action is irreversible.**

## Slash Commands

Connection profiles can be managed using the following slash commands.

1. `/profile [name]` - switch to a profile if the argument is provided, or get the name of the current profile if not.
2. `/profile-create [name]` - saves the current settings as a new profile with the provided name.
3. `/profile-list` - returns a JSON-serialized array of available profile names.
4. `/profile-get [name]` - gets the details of the profile with the provided name as a JSON-serialized object.
5. `/profile-update` - updates the selected profile with the current settings.
