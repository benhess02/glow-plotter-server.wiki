## Coordinate Space

The plotter's coordinate space is a cube spanning from -1 to 1 along all three axes.

The X/Y plane through the origin from the perspective of the camera (looking towards -Z):
```
(-1, 1, 0)      (1, 1, 0)
+---------------+
|               |
|               |
|       +       |
|       (0, 0)  |
|               |
+---------------+
(-1, -1, 0)     (1, -1, 0)
```

The Y/Z plane through the origin from the right of the camera (looking towards -X):
```
        (0, 1, 1)      (0, 1, -1)
        +---------------+
        |               |
Camera  |               |
+       |       +       |
        |       (0, 0)  |
        |               |
        +---------------+
        (0, -1, 1)     (0, -1, -1)
```

## Plot Submission Format

Plot submissions are specified as JSON object containing the name of the plot and a list of commands to be run in order.

```
{
    "name": "<plot name>",
    "commands": [<commands>]
}
```

The following example plots a square on the X/Z plane at Y=-0.5:
```
{
    "name": "A Very Cool Plot",
    "commands": [
        { "op": "move", "x": -0.5, "y": -0.5, "z": -1 },
        { "op": "set_color", "r": 0, "g": 255, "b": 0 },
        { "op": "move", "x": 0.5, "y": -0.5, "z": 0 },
        { "op": "move", "x": 0.5, "y": -0.5, "z": -1 },
        { "op": "move", "x": -0.5, "y": -0.5, "z": -1 }
    ]
}
```

## Commands

Commands are specified as a JSON object with an 'op' field containing the action to execute, along with additional fields specifying the parameters.

### `move`
Moves in a straight line to the absolute target position.

Parameters:
* `x` - The X coordinate of the target position.
* `y` - The Y coordinate of the target position.
* `z` - The Z coordinate of the target position.

Example:
`{ "op": "move", "x": -0.5, "y": -0.5, "z": -1 }`

### `set_color`
Sets the color to the specified sRGB value provided as red, green, and blue channels from 0 to 255. Setting all three channels to zero will turn the LED off entirely and can be used to move the LED without plotting a line.

Parameters:
* `r` - The red channel.
* `g` - The green channel.
* `b` - The blue channel.

Example:
`{ "op": "set_color", "r": 0, "g": 255, "b": 0 },`

## Endpoints

The domain for all endpoints is `https://glow.rcdis.co`.

### GET `/api/plots`

Returns the current plot queue in the form of a JSON list.

Each item contains the following fields:
* `id` - The unique id of the plot in the form of a [UUID v4](https://en.wikipedia.org/wiki/Universally_unique_identifier).
* `time` - The time the plot was submitted in the form of a [Unix timestamp](https://en.wikipedia.org/wiki/Unix_time).
* `name` - The name of the plot.
* `author` - Author of the plot.
* `status` - The current status of the plot (`QUEUED`, `PLOTTING`, `FINISHED`, or `FAILED`).

Example response:
```
[
    {
        "author": "Ben Hess",
        "id": "7d2ff9af-6bd1-4c25-b530-292224c4faa3",
        "name": "Test",
        "status": "FINISHED",
        "time": 1797015983
    },
    {
        "author": "Tracey Le",
        "id": "7dcc58eb-020a-46b2-9672-3aafdd4478d6",
        "name": "Ice Cream Sunset",
        "status": "FINISHED",
        "time": 1797037827
    }
]
```

### POST `/api/submit`

Submits a plot to the queue. The body of the request is a JSON object in the plot submission format [specified above](#plot-submission-format).

If the plot is successfully submitted to the queue, the response is a JSON object containing the field `id`. This is the submitted plot's id in the form of a [UUID v4](https://en.wikipedia.org/wiki/Universally_unique_identifier).

Example response:
```
{"id": "7d2ff9af-6bd1-4c25-b530-292224c4faa3"}
```

## Plot Queue

Plots are stored for 24 hours on-site. (Please make sure to save your images after rendering on the light plotter)