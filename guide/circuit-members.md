[All tools](README.md) · [Power](README.md#power) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/CircuitMembers.png) Circuit Members

Select the load elements served by one power circuit.

**GSI → Power → Circuits → Circuit Members**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open a project with power circuits. The list covers the host model.

## Steps

1. Choose a circuit by panel, circuit number or load name.
2. Read the connected terminal list and its panel reference.
3. Choose rows and use Select or Show.

## Example

| Circuit | Action | Terminals | Section |
| --- | --- | --- | --- |
| LP1 / 7 | Circuit Members | 8 | Power |

## Check your result

A lighting circuit with eight terminals returns eight load rows.

## What to watch for

The source panel is excluded. Spare and space entries are ignored.

---

[← All tools](README.md) · [Circuit Paths →](circuit-paths.md)
