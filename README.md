# Ellystitch

Ellystitch turns a needlepoint stitch plan into a PNG image: a grid with colored
lines showing where each stitch goes. Use it to try color combinations, plan a
design, or make a chart you can open and print.

The stitch plan is a **YAML file**—a plain text file containing colors and stitch
coordinates. You can start with the included mushroom example without writing
Python or learning to program. There is no graphical design window; you run a
short command and then open the resulting picture.

## Support

This software is shared as-is and is not supported. I do not provide technical
support or help with installation, setup, or running it. If you are unsure how
to follow these instructions, please ask someone else with the relevant computer
experience to help you. You are welcome to report bugs or suggest features on
GitHub, but doing so does not come with a promise of assistance or a fix.

## What you need

- A Windows PC or a Mac.
- **Python 3**, the program that runs Ellystitch. Installation steps are below.
- An internet connection for downloading the software and its two helper
  packages: **Pillow** (draws the picture) and **PyYAML** (reads the stitch plan).
- A plain text editor if you want to change a pattern. Notepad on Windows works;
  on Mac, TextEdit works when set to **Format → Make Plain Text**.

You do not need to install Make, Perl, or Git for the instructions below.

## 1. Download Ellystitch

1. Open the [Ellystitch repository](https://github.com/dwmarshall/ellystitch).
2. Click the green **Code** button, then **Download ZIP**.
3. On Windows, right-click the downloaded ZIP and choose **Extract All**. On Mac,
   double-click it to unpack it.
4. Open the extracted folder, usually named `ellystitch-main`. You should see
   `create_mesh.py`, `requirements.txt`, and an `examples` folder. Keep these
   files together. Do not run the software from inside the ZIP.

The mushroom example comes with this download. The larger template collection
is stored separately; see [More patterns](#more-patterns) when you are ready.

## 2. Install Python

### Windows

1. Visit the official [Python downloads for Windows](https://www.python.org/downloads/windows/)
   and install the Python install manager. Follow its setup prompts to install
   a current stable Python 3 release.
2. Open **PowerShell** from the Start menu. This is a window where you can type
   instructions to your computer.
3. Enter this command and press Enter:

   ```powershell
   py --version
   ```

   You should see `Python 3...`. If you used an older Python installer, enable
   its **Add Python to PATH** option during installation. Close and reopen
   PowerShell after installing.

### Mac

1. Visit the official [Python downloads for macOS](https://www.python.org/downloads/macos/).
   Choose a current stable Python 3 release and download its macOS installer
   (`.pkg` file). Open it and follow the installation steps.
2. Open **Terminal** from **Applications → Utilities**, or find it using Spotlight.
3. Enter this command and press Return:

   ```sh
   python3 --version
   ```

   You should see `Python 3...`. Use the Python you installed from python.org
   for these instructions.

## 3. Open your Ellystitch folder in the command window

Commands must run from the folder containing `create_mesh.py`.
Copy each command without the surrounding code box, and press Enter or Return.

### Windows (PowerShell)

In File Explorer, open the extracted `ellystitch-main` folder. Click the address
bar and copy its full path. In PowerShell, type `cd ` followed by that path in
double quotes. For example, replacing the path with your own:

```powershell
cd "C:\Users\YourName\Downloads\ellystitch-main"
```

### Mac (Terminal)

In Terminal, type `cd `, including the space. Drag the extracted
`ellystitch-main` folder from Finder into the Terminal window, then press Return.
Dragging the folder fills in its location for you.

## 4. Install the helper packages (once per downloaded copy)

First create a `.venv` folder. This keeps Ellystitch's Python packages together
and separate from other software. The commands below use that folder directly;
you do not need to activate it or change PowerShell security settings.

**Windows:**

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

**Mac:**

```sh
python3 -m venv .venv
./.venv/bin/python -m pip install -r requirements.txt
```

Wait until installation finishes and the command prompt returns. These packages
are listed in [requirements.txt](requirements.txt). This setup follows Python's
[virtual environment installation guide](https://packaging.python.org/en/latest/guides/installing-using-pip-and-virtual-environments/).

## 5. Make your first chart

The example is a raspberry mushroom with cream spots, green grass, and golden
stars. Run the command for your computer:

**Windows:**

```powershell
.\.venv\Scripts\python.exe create_mesh.py --threads examples/moonlight-mushroom.yaml --output mushroom.png
```

**Mac:**

```sh
./.venv/bin/python create_mesh.py --threads examples/moonlight-mushroom.yaml --output mushroom.png
```

When you see `Mesh image saved as: mushroom.png`, look in your `ellystitch-main`
folder. Double-click **mushroom.png** to view it. You can print it from your image
viewer. The picture is a chart preview; its printed size does not automatically
match your canvas mesh count.

Running the command again with the same output name replaces that picture.
Choose a different name, such as `blue-mushroom.png`, to keep multiple versions.

**Next time:** open PowerShell or Terminal, return to the Ellystitch folder as
in step 3, and run the chart command. You only need to repeat installation if
you download a fresh copy or remove the `.venv` folder.

## Change the colors or make your own pattern

Make a copy of `examples/moonlight-mushroom.yaml` called `my-pattern.yaml` in
the same `examples` folder. Open your copy in a plain text editor.

Near the top you will find lines like:

```yaml
colors:
  cap: &cap "#b84a78"
```

Change `"#b84a78"` to `"blue"` or another quoted hex color, such as `"#663399"`.
Keep `cap: &cap` as written: it gives that color a name used by the stitches
below. Keep the quotes around hex colors; otherwise YAML treats `#` as a comment.
Save the file as plain text with a `.yaml` ending, rather than `.yaml.txt`.

The colors are screen colors, rather than thread brand or shade numbers. Choose
your physical threads by comparing the preview with your own thread palette.

To render your copy, use the same chart command as before, changing
`examples/moonlight-mushroom.yaml` to `examples/my-pattern.yaml` and
`mushroom.png` to `my-pattern.png`.

Each stitch is a line between two positions on the grid. For example:

```yaml
threads:
  - color: "purple"
    paths:
      - start: [2, 4]
        end: [6, 8]
```

The first number moves across to the right; the second moves downward. Positions
start at zero in the upper-left corner. This example draws one purple stitch
from column 2, row 4 to column 6, row 8. The chart automatically grows to fit the
largest coordinates. Preserve the indentation and use spaces instead of tabs
when editing YAML.

For a larger image, add `--cell-size 30` to your chart command. For thicker
stitch lines, add `--thread-width 5`. These change the picture, not the stitch
coordinates or the physical canvas count.

## More patterns

The [ellystitch-patterns repository](https://github.com/dwmarshall/ellystitch-patterns)
contains the larger collection of templates and color settings. It is connected
to this project as a **Git submodule**, which means a separate repository linked
inside this one. GitHub's ZIP download does not include its contents.

You can still use the collection without Git:

1. Open that repository and choose **Code → Download ZIP**, then extract it.
2. Copy a YAML file from its `templates` folder into your Ellystitch `examples`
   folder, using a new name.
3. Open the copy in your text editor. If it contains placeholders such as
   `__COLOR1__` and `__COLOR2__`, replace every occurrence with a color name such
   as `red` or `navy`. For a hex color, include quotes, for example `"#663399"`.
4. Render that copy with the chart command, using its filename after `--threads`.

Files ending in `.settings.mk` are color presets for the optional Make workflow;
they are not YAML stitch plans and cannot be passed to `--threads`.

If you already use Git, clone with the submodule included:

```sh
git clone --recurse-submodules https://github.com/dwmarshall/ellystitch.git
```

For an existing Git clone, run `git submodule update --init --recursive` inside
it. On Windows, use `patterns/templates/` and `patterns/settings/` directly if
the root `templates` and `settings` shortcuts do not work.

## Reuse a pattern with color placeholders

A placeholder such as `__COLOR1__` means “put my first chosen color here.”
Every occurrence of that placeholder gets the same color. `__COLOR2__` is your
second color, and so on. This lets you try new palettes without editing the
stitch coordinates or changing the original template.

For example, a template might contain:

```yaml
colors:
  petals: &petals __COLOR1__
  leaves: &leaves __COLOR2__
```

The optional **Make workflow** fills these placeholders before drawing the chart.
The variable names are `COLOR1`, `COLOR2`, etc., without the surrounding
underscores. The Python script by itself does not substitute placeholders or
read settings files.

The commands below are for **Mac Terminal** and require `make`, Perl, and the
standard Mac command-line tools. If `make` is missing, install Apple's Command
Line Tools. First enable the Python environment from step 4 in your current
Terminal window:

```sh
source .venv/bin/activate
```

On Windows, the included Makefile is not a native PowerShell workflow and uses
Mac-style temporary-file commands. Use the manual color replacement method
above with the Windows Python commands unless you have adapted those tools.

### Choose colors on the command line

With the pattern collection downloaded at `patterns/`, this example supplies
all six colors used by the striped template:

```sh
make mesh TEMPLATE=patterns/templates/stripes-side.yaml OUTPUT=stripes.png COLOR1=red COLOR2=orange COLOR3=gold COLOR4=green COLOR5=blue COLOR6=purple
```

For hex colors, quote the value on the command line: `COLOR1="#663399"`.
Supply every numbered color used in your template. If a color is missing,
Make stops and lists the unresolved placeholders. The original YAML stays
unchanged; Make creates a temporary copy with your chosen colors.

### Save a palette in a settings file

A settings file is a plain text file containing the template path and your
color choices. Save this example as `my-palette.settings.mk` in the Ellystitch
folder:

```makefile
TEMPLATE = patterns/templates/stripes-side.yaml

COLOR1 ?= red
COLOR2 ?= orange
COLOR3 ?= gold
COLOR4 ?= green
COLOR5 ?= blue
COLOR6 ?= purple
```

`TEMPLATE` chooses the stitch plan. `?=` supplies a default color that you can
override. Render the saved
palette with:

```sh
make mesh SETTINGS=my-palette.settings.mk OUTPUT=my-stripes.png
```

Try a different first color while keeping the other saved colors:

```sh
make mesh SETTINGS=my-palette.settings.mk OUTPUT=violet-stripes.png COLOR1="#663399"
```

In a **settings file**, write hex colors with a backslash before `#`, rather
than quotes, because Make treats `#` as a comment:

```makefile
COLOR1 ?= \#663399
```

These are three different formats: use `"#663399"` in YAML,
`COLOR1="#663399"` on the command line, and `COLOR1 ?= \#663399` in settings.
You can keep several settings files for different palettes and reuse the same
template for each one. Always give each preview a different `OUTPUT` filename
if you want to keep the pictures for comparison.

## If something goes wrong

| What you see | What to try |
| --- | --- |
| `py` or `python3` is not recognized or not found | Install Python using step 2, then close and reopen the command window. |
| `No module named PIL` or `No module named yaml` | Repeat step 4 and use the `.venv` Python path shown in step 5. |
| Cannot open `create_mesh.py`, or cannot find `requirements.txt` | Return to the extracted Ellystitch folder using step 3. |
| Cannot find `.venv` or its Python program | Check that you are in the right folder and have completed step 4. |
| A blank grid appears | Check the filename after `--threads`. The current program draws a blank grid if the input file is missing. |
| An error mentions a color or `__COLOR1__` | Use a color name such as `blue` or a quoted hex color. Replace all template placeholders before rendering. |
| An error mentions YAML, a scanner, or a parser | Check indentation, brackets, and quotes in the pattern file. Use spaces, not tabs. |
| `make` is not recognized | Use the Python commands in this README; Make is optional. |

If a path or filename contains spaces, put it in double quotes, for example
`--output "my mushroom.png"`.

## Report a problem or suggest a feature

If something is not working, or you have an idea for making Ellystitch more
useful, [create a GitHub issue](https://github.com/dwmarshall/ellystitch/issues).
An issue is a message where we can discuss a problem or feature request.
**You need a GitHub account to create one.** If you do not have an account,
[sign up for GitHub](https://github.com/signup), then sign in.

1. Open the [Issues page](https://github.com/dwmarshall/ellystitch/issues) and
   check whether someone has already reported the same problem or idea. If so,
   you can add a comment to that issue.
2. Click **New issue** and choose the appropriate type if GitHub offers a choice.
3. Give it a short, descriptive title, such as “Mushroom chart will not open on
   Windows” or “Add a way to show thread shade numbers.”
4. Describe your problem or idea, then submit the issue.

For a **problem**, include whether you use Windows or Mac, the command you ran,
what you expected, and what happened instead. Copy the full error message if
there is one. A screenshot and the YAML file that caused the problem can help;
you can attach files to the issue. Remove any personal information before
posting, since issues in a public repository are visible to everyone.

For a **feature request**, explain what you would like to do and how it would
help your needlepoint work. You do not need to know how to program or propose
a technical solution.
