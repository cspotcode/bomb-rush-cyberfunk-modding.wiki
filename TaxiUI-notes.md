WRT custom maps in the taxi menu, I think this is do-able.

- Hook `TaxiUI.Activate` to add additional menu items
- Hook `TaxiUI.StageButtonClicked` to store the custom map ID from the button somewhere

To do the actual map switching, can be the existing custom map mechanism, or if we want to play by the vanilla game's rules:

- Hook `BaseModule.SwitchStage` to construct a custom subclass of `SwitchStageInstruction` or `ASceneSetupInstruction`

It looks like stage switching is generic, powered by `ASceneSetupInstruction` objects
So if we implement our own subclass, we can load stages from custom asset bundles.
And it'll do all the vanilla loading screen and whatever.

There are implementations that load a map additively, and implementations that unload the old map when loading the new one

Still more to learn but seems promising