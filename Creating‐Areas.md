# Creating Areas

AreaRegen uses selected areas to know which blocks it should protect or restore.

## Selection Tool

Use the wand command:

```text
/arearegen wand
```

Then select two corners:

- Left-click the first corner.
- Right-click the second corner.

The selected space between both corners becomes the area.

## Create An Area

After selecting both corners, run:

```text
/arearegen create <areaName>
```

Example:

```text
/arearegen create mine1
```

## Edit An Area Selection

Select two new corners, then run:

```text
/arearegen edit-selection <areaName>
```

## Regenerate An Area Manually

```text
/arearegen regen <areaName>
```

This is useful for testing or for manually resetting an area.

## List Areas

```text
/arearegen list-areas
```

## Tips

- Start with small areas while testing.
- Avoid creating unnecessarily huge areas.
- Use separate areas for separate gameplay purposes.
- Use material filters if only certain blocks should regenerate.
