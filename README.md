# ViewBox Fit Planner

Calculate scale and centered offsets for fitting a source rectangle into a destination frame.

![Sample run from ViewBox Fit Planner](docs/demo.webp)

## Run

Install Node.js 22 or newer. Run these commands from the repository root.

```sh
node app.mjs sample.json
```

Replace `sample.json` with a JSON file following the same structure. The app prints a JSON report to standard output.

source and target hold positive width and height. contain fits all content; cover fills the destination and can crop it. Offsets center the result and can be negative for cover.

## Verify

Run `python check.py` with Python 3.11 or newer after the build step when applicable. The check verifies the bundled scenario and confirms that an invalid input returns an error.

## Report field `cropPerSide`

Show centered horizontal and vertical cropping per edge in target units. Contain mode returns two zeros. JSON input supports UTF-8 with or without a byte order mark.
