# Controller drawings (Import art)

Grippy's Controller tab shows a drawing of your controller that lights up as you press buttons.
Built in are an Xbox Series drawing (used for every Xbox-type controller, including GameSir and
other brands) and simple outlines for DualSense and DualShock 4.

You can replace the drawing for any controller with your own: finished vector drawings in SVG
format, one file per view. Grippy only shows them; there is no drawing or editing inside the app.
Make or edit the files in any vector editor (Inkscape, Illustrator, Affinity Designer, Figma, ...).

## Importing

Controller tab > **Import art...** takes either the SVG files or **one zip file** that holds them.
Pick the controller it is for, then pick the zip (or the SVGs). Grippy unpacks a zip into a
temporary folder, uses the `.svg` files in it (also inside one folder in the zip), and deletes the
temporary folder when it is done.

## The files

- One SVG file per view: **front** (required), **back**, **top** and **bottom** (all optional).
- Put the view in the file name, for example `mypad-front.svg`, `mypad-back.svg`, `mypad-top.svg`,
  `mypad-bottom.svg`.
  (A single file is always taken as the front.)
- Any size. Grippy fits the drawing, centered, into its 480 x 312 picture area. Use the `viewBox`
  to frame it; a 480 x 312 viewBox (`viewBox="0 0 480 312"`) maps 1:1.
- The back view is seen from behind, so the controller's right side is on the left of the picture.
- The top view is seen from above, the bottom view from below. A view without buttons is fine:
  it is still shown, so you can look at the controller from every side.

## Button ids

Give each button's shape an `id` that is Grippy's name for that input. When the input is pressed,
that shape lights up. Everything without such an id is drawn as plain drawing.

| id | input | id | input |
|---|---|---|---|
| `A` `B` `X` `Y` | face buttons (on PlayStation: cross, circle, square, triangle) | `UP` `DOWN` `LEFT` `RIGHT` | D-pad, one shape per direction |
| `LB` `RB` | bumpers (L1 / R1) | `GUIDE` | Xbox / PS button |
| `LT` `RT` | triggers (L2 / R2): fill as you pull | `SHARE` | Share / Capture button (never lights up) |
| `VIEW` `MENU` | View and Menu (Create and Options) | `TOUCH` | touchpad click |
| `LS` `RS` | sticks: see below | `MUTE` | mute button |
| `MODE` | mode / profile button | `L4` `R4` `L5` `R5` | extra back buttons and paddles |

- Ids ignore upper and lower case (`ls` works).
- Put the id on a group (`<g id="LS">...</g>`) when a button is made of several shapes.
- **Sticks**: give `LS` / `RS` to the stick's outer ring (or a group around the whole stick).
  Grippy draws the moving cap inside it and a dot that shows the stick position.
- **Triggers** fill with how far they are pulled.
- Buttons Windows doesn't report for that controller are drawn with a dashed outline:
  `MODE`, `L4`, `R4`, `L5`, `R5` and `SHARE` always (Windows keeps the Share button to itself);
  `TOUCH` and `MUTE` except on PlayStation controllers. The PlayStation Create button is `VIEW`.
- A button shape may be invisible (`fill="none" stroke="none"`) when the drawing around it already
  shows the button: Grippy only needs its outline to light it up.
- When a face button, Guide, View or Menu lights up, Grippy draws its symbol on top.

## What is supported

Shapes: `path` (all commands, including arcs), `rect` (with `rx` / `ry`), `circle`, `ellipse`,
`line`, `polyline`, `polygon`, and `g` groups with `transform` (matrix, translate, scale, rotate,
skewX, skewY).

Style: `fill`, `stroke`, `stroke-width`, `fill-opacity`, `stroke-opacity`, `opacity`,
`fill-rule`, `stroke-linecap`, `stroke-linejoin`, `display: none` and `visibility: hidden`, given
as attributes, in `style="..."`, or as simple class rules (`.name { ... }`) in a `<style>` block.
Colors: `#rgb`, `#rrggbb`, `#rrggbbaa`, `rgb()`, `rgba()`, common color names, `none`.
`currentColor` is Grippy's line color.

Not supported (ignored): text (convert it to paths), embedded images, `use` / `symbol`, clipping
and masks, filters, dashes. Gradients and patterns are drawn as a flat color.

Grippy draws the file in its own colors. The window is dark, so draw light lines on a dark body.
Grippy's built-in drawing uses `#262A32` for the body and `#A3A9B5` for lines, with 1.5 px lines
at 480 x 312.

## Example

A minimal front view:

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 312">
  <path d="M 120 60 H 360 A 100 100 0 0 1 360 260 H 120 A 100 100 0 0 1 120 60 Z"
        fill="#262A32" stroke="#A3A9B5" stroke-width="2"/>
  <g fill="#1E2128" stroke="#A3A9B5" stroke-width="1.5">
    <circle id="LS" cx="150" cy="130" r="28"/>
    <circle id="RS" cx="300" cy="200" r="28"/>
    <circle id="A" cx="340" cy="150" r="12"/>
    <circle id="B" cx="364" cy="126" r="12"/>
    <circle id="X" cx="316" cy="126" r="12"/>
    <circle id="Y" cx="340" cy="102" r="12"/>
    <rect id="UP" x="171" y="170" width="18" height="20" rx="3"/>
    <rect id="DOWN" x="171" y="206" width="18" height="20" rx="3"/>
    <rect id="LEFT" x="151" y="189" width="20" height="18" rx="3"/>
    <rect id="RIGHT" x="189" y="189" width="20" height="18" rx="3"/>
    <circle id="GUIDE" cx="240" cy="100" r="14"/>
    <rect id="VIEW" x="196" y="126" width="20" height="12" rx="6"/>
    <rect id="MENU" x="264" y="126" width="20" height="12" rx="6"/>
  </g>
</svg>
```

A complete set with every id (front, back and top) is in [`art-example`](art-example).

## Importing

1. Connect the controller and open Grippy's **Controller** tab.
2. Under **Drawing** (bottom right), click **Import art...**.
3. Choose which controller the drawing is for. The connected one is first. For brands whose
   controller shows up with different ids in different modes, choose "Any ... controller".
4. Select the files: hold Ctrl and click the front, back, top and bottom files, then click Open.

Grippy checks every file first; if one can't be used it says why and changes nothing. It then copies
the files into the app folder, at `Data\Art\<VID>_<PID>\front.svg` (and `back.svg`, `top.svg`,
`bottom.svg`).
`<VID>_<PID>` is the controller's USB id, for example `045E_0B12`; `0000` as the PID means any
controller from that maker. Importing again for the same controller replaces the earlier set.

When Grippy starts, or after an import, a matching folder replaces the built-in drawing: first the
exact id, then the maker's `0000` folder. Without a match, the built-in drawing is used.

**Remove imported art** asks which imported drawing to remove and goes back to the built-in
drawing for that controller. Your own SVG files are never touched.

Imported drawings are not part of the settings copy outside the app folder. Uninstall deletes them
with the rest of the `Data` folder. Updates keep them.
