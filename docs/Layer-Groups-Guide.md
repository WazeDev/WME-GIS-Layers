# Layer Groups Guide

Layer Groups let you save your current map setup (selected regions, visible layers, and display options) and load it again later with one click.

Written for: WME users who use this script and want to save and reuse layer setups.

## What a group saves

When you save a group, it records:

- Selected regions (countries, states, and other subdivisions)
- Visible GIS layers
- Which settings sections are collapsed or expanded
- Address label display
- Fill parcels option
- Font family and font size

## Create and save a group

1. Open the **Settings** tab in the WME GIS Layers panel.
2. Expand the **Layer Groupings** section.
3. Click **Manage Custom Groups**. The *Layer Groups* dialog opens.
4. Set up the map the way you want it saved:
   - Select the regions you need.
   - Turn on the GIS layers you need.
   - Adjust display options if needed.
5. In the **Current Selection** section, click **Save as Group**.
6. Type a name for the group and click OK.
7. Click OK on the confirmation message.

If the name is already used, you'll be asked whether to overwrite the existing group. Choose OK to replace it, or Cancel to keep the old one.

## Load a saved group

1. Open **Settings → Layer Groupings → Manage Custom Groups**.
2. In the **My Saved Groups** section, pick a group from the drop-down.
3. Click **Load Group**.

The script applies the group's regions, layers, and display options, then refreshes the panel. The dialog closes when loading finishes.

## Delete a group

1. Open **Manage Custom Groups**.
2. Pick the group in **My Saved Groups**.
3. Click **Delete Group** and confirm.

Deleting a group cannot be undone.

## Clear your current setup

**Clear All** in the *Current Selection* section removes all selected regions and visible layers. It asks for confirmation first. It does not delete any saved groups.

## Tips

- Save groups with clear names, such as `Dallas Parcels` or `Ohio Rural Roads`.
- After loading a group, check the Layers tab to confirm the layers you expected are on.
- Groups are stored in your browser's local storage. They stay on this computer and browser profile, and they are not shared with other users. Clearing site data in your browser removes them.

## Troubleshooting

- **The group doesn't appear in the drop-down:** Save it again, then close and reopen the dialog. If it still doesn't appear, check that the browser isn't blocking local storage for waze.com.
- **Load Group says "Please select a group to load":** Choose a group from the drop-down first. The drop-down shows "Select group..." until you do.
