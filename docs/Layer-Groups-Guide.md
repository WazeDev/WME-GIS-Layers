# Layer Groups Guide

Layer Groups let you save your current map setup (selected regions, visible layers, and display options) and load it again later with one click.

Written for: WME users who use this script and want to save and reuse layer setups.

## Where to find it

Layer Groupings is on the **Layers** tab, in the region selector, just below **Clear All Regions**. Click its header to expand or collapse it. The section remembers whether it was collapsed.

It contains:

- **Saved layer group** drop-down: shows "Select group..." until you pick a group, or "No groups saved" if you have none.
- **Load Group**: loads the group selected in the drop-down. Disabled until you pick a group.
- **Manage Groups**: opens the *Layer Groups* dialog, where you save, overwrite, load, and delete groups.
- **Load All Layers**: loads the layers for every country, state, and region so you can build groups from any area. It is slower, and it shows a message when it finishes.

Layer Groupings is no longer in the Settings tab.

## What a group saves

When you save a group, it records:

- Selected regions (countries, states, and other subdivisions)
- Visible GIS layers
- Which settings sections are collapsed or expanded
- Address label display
- Fill parcels option
- Font family and font size

## Create and save a group

1. Open the **Layers** tab and expand **Layer Groupings**.
2. Click **Manage Groups**. The *Layer Groups* dialog opens.
3. Set up the map the way you want it saved:
   - Select the regions you need.
   - Turn on the GIS layers you need.
   - Adjust display options if needed.
4. In the **Current Selection** section, click **Save as Group**.
5. Type a name for the group and click OK.
6. Click OK on the confirmation message.

If the name is already used, you'll be asked whether to overwrite the existing group. Choose OK to replace it, or Cancel to keep the old one.

## Load a saved group

**From the Layers tab:**

1. Expand **Layer Groupings**.
2. Pick a group in the drop-down.
3. Click **Load Group**.

**From the dialog:**

1. Click **Manage Groups**.
2. In the **My Saved Groups** section, pick a group from the drop-down.
3. Click **Load Group**. The dialog closes when loading finishes.

Either way, the script applies the group's regions, layers, and display options, then refreshes the panel. While a group loads, the buttons show "Loading..." and are disabled.

## Delete a group

1. Open **Manage Groups**.
2. Pick the group in **My Saved Groups**.
3. Click **Delete Group** and confirm.

Deleting a group cannot be undone.

## Clear your current setup

**Clear All** in the *Current Selection* section of the dialog removes all selected regions, visible layers, and collapsed-section settings. It asks for confirmation first. It does not delete any saved groups. This is separate from the **Clear All Regions** button above Layer Groupings.

## Tips

- Save groups with clear names, such as `Dallas Parcels` or `Ohio Rural Roads`.
- After loading a group, check the Layers tab to confirm the layers you expected are on.
- Groups are stored in your browser's local storage. They stay on this computer and browser profile, and they are not shared with other users. Clearing site data in your browser removes them.

## Troubleshooting

- **I can't find Layer Groupings:** It moved from the Settings tab to the **Layers** tab, in the region selector.
- **The group doesn't appear in the drop-down:** Save it again, then close and reopen the dialog. If it still doesn't appear, check that the browser isn't blocking local storage for waze.com.
- **Load Group is disabled on the Layers tab:** Choose a group from the drop-down first. The drop-down shows "Select group..." until you do.
- **Load Group says "Please select a group to load":** Choose a group from the drop-down in the dialog first.
- **The drop-down says "No groups saved":** You haven't saved a group yet. Use **Manage Groups** → **Save as Group**.
