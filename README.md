# WindowFrame

In-game windows for Unreal Engine UMG: a top bar with icon, title and your own buttons, maximize and close, drag
from the top bar, resize from every edge and corner, click-to-front, and docking to any edge of the screen. Put any
UMG widget inside. Works from Blueprint and C++.

**Try it first:** [playable demo for Windows](https://github.com/ApexaGames/WindowFrame/releases/tag/demo-1.0) (no engine needed).

![WindowFrame windows docked to the edges of the screen](images/windowframe.png)

Windows live on a **Canvas Panel** in your UI. They are in-viewport widgets, not separate OS windows.

- Engine: Unreal Engine 5.8
- Platform tested: Windows (Win64)
- Module: one Runtime module, `WindowFrame`. Depends only on engine modules (Core, CoreUObject, Engine, UMG, Slate,
  SlateCore, InputCore; Projects privately).

---

## Contents

1. [Installation](#installation)
2. [Blueprint quick start](#blueprint-quick-start)
3. [C++ quick start](#c-quick-start)
4. [The window](#the-window)
5. [Style](#style)
6. [Top bar buttons and toggles](#top-bar-buttons-and-toggles)
7. [Docking](#docking)
8. [Saving and restoring layouts](#saving-and-restoring-layouts)
9. [Default host: opening windows from anywhere](#default-host-opening-windows-from-anywhere)
10. [Reference](#reference)
11. [Limits](#limits)
12. [The demo project](#the-demo-project)
13. [Support](#support)

---

## Installation

1. **Get it.** Add WindowFrame to your library on Fab, then in the Epic Games Launcher open **Unreal Engine > Library >
   Fab Library**, find WindowFrame and click **Install to Engine** (choose your engine version).
2. **Enable it.** Open your project, go to **Edit > Plugins**, search "WindowFrame", tick **Enabled** and restart the
   editor.
3. **Check it.** In the Content Browser, open **Settings** and tick **Show Plugin Content**. The plugin's content is under
   **WindowFrame Content**: `Widgets/WBP_WindowFrame` (the window skin), `Icons`, `Materials`.
4. **C++ projects only:** add `"WindowFrame"` to `PublicDependencyModuleNames` (or `PrivateDependencyModuleNames`) in
   your module's `.Build.cs`, then rebuild. Blueprint-only projects need nothing more.

To install it into one project instead of the engine, copy the `WindowFrame` folder into your project's `Plugins`
folder (create it if missing). A C++ project then builds the plugin with the project; a Blueprint-only project
needs the plugin built once, so install to the engine instead.

Then follow the Blueprint or C++ quick start below.

## Blueprint quick start

1. **A canvas.** Make a Widget Blueprint for your HUD with a **Canvas Panel** as its root (tick *Is Variable*). Add the
   HUD to the viewport as usual.
2. **Your content.** Make a second Widget Blueprint with what the window should show: a list, some sliders, anything.
3. **Spawn the window.** In the HUD, call **Spawn Window**:
   - *Frame Class*: `WBP_WindowFrame` (the plugin's skin, in `WindowFrame Content/Widgets`)
   - *Target Canvas*: your Canvas Panel
   - *Content*: your content widget (Create Widget first)
   - *Title*, *Spawn Position*, *Spawn Size*: canvas units, top-left origin
4. **Optional touches** on the returned window:
   - **Set Icon Texture** for the top bar icon (none = a small dot grid).
   - **Set Show Dock Button**, and set **Can Drag Dock Left / Right / Bottom / Top** to allow drag-to-dock.
   - Change **Style** (colours, corner radius, top bar height...), then call **Refresh Chrome**.

> Spawning in Event Construct works, but the canvas has no size there yet. If you place windows relative to the
> screen size (docked right, centred...), spawn them on the first Tick where the canvas's cached size is larger than
> zero. The demo HUD does exactly this.

That is a complete, working window: drag it by the top bar, resize it from any edge, maximize it, close it.

## C++ quick start

```cpp
#include "WindowFrameBase.h"

// RootCanvas: the UCanvasPanel your HUD widget owns. FrameClass: WBP_WindowFrame (TSubclassOf<UWindowFrameBase>).
UWindowFrameBase* Window = UWindowFrameBase::SpawnWindow(this, FrameClass, RootCanvas, MyContentWidget,
    FText::FromString(TEXT("Inventory")), FVector2D(40.f, 40.f), FVector2D(360.f, 420.f));

Window->bCanDragDockLeft = true;
Window->bCanDragDockRight = true;
Window->Style.CornerRadius = 6.f;
Window->RefreshChrome();
```

Add `"WindowFrame"` to your module's dependencies. Full member documentation is in `WindowFrameBase.h`.

## The window

| Want | Use |
|------|-----|
| Replace the content | `Set Window Content` |
| Close hides instead of destroying (keeps position, size, scroll) | `bHideOnClose` |
| React to the close button | `On Close Requested` |
| No close / maximize button | `bShowCloseButton`, `Set Show Maximize Button` |
| Fixed size | `Set Allow Resize (false)` |
| Smallest size | `MinSize` |
| Content fills the window instead of scrolling | `Set Scroll Content (false)` |
| Bring to front, maximize from code | `Bring To Front`, `Toggle Maximize` |
| Subtitle, title tooltip | `Set Window Subtitle`, `Set Title Tool Tip` |
| Is the user dragging or resizing it right now? | `Is Being Arranged` |

Clicking anywhere in a window brings it to the front and makes it the active window; the active window shows a thin
line in `Style.FocusColor` under its top bar (console variable `windowframe.FocusMark 0` turns that off).

## Style

`Style` (`FWindowChromeStyle`) holds the look. Change it, then call **Refresh Chrome**.

| Group | Fields |
|-------|--------|
| Colours | `TopBarColor`, `ContentColor`, `BorderColor`, `FocusColor`, `TitleColor`, `IconTintColor` |
| Shape | `CornerRadius`, `BorderThickness`, `OutlineWidth`, `Softness` |
| Top bar | `TopBarHeight`, `TitleFont` |
| Icons | `IconSize`, or `IconTopBarFraction` > 0 to size every top bar icon as a fraction of `TopBarHeight` |
| Buttons | `TopBarButtonWidthFraction` (1 = square buttons), `ToggleOnTintColor`, `ToggleOffOpacity` |
| Content | `ContentPadding` |
| Shadow | `bShowShadow`, `ShadowColor`, `ShadowSize`, `ShadowOffset` |

`RenderMode` picks the shape. `SimpleRounded` (default) draws rounded corners and needs nothing else. `CutCornerMaterial`
draws cut (chamfered) corners with the plugin's `M_WindowCutCorner` material; `CornerRadius` is the cut size and
`BorderThickness` / `Softness` shape its edge. To use your own material, set `CutCornerMaterial` on the window class;
it needs the parameters `FillColor`, `BorderColor`, `BorderThickness`, `Softness`, `CutTL`, `CutTR`, `CutBL`, `CutBR`
and `Size` (the area in pixels).

One texture of about 256 px with mipmaps serves every icon size. Icons are tinted, so white icons on a transparent
background work best. The plugin's own icons are in `WindowFrame Content/Icons`.

To restyle many windows at once, keep one "style this window" function and call it for each window (the demo's
Window style panel works this way).

## Top bar buttons and toggles

- **Add Top Bar Button** (icon, tooltip, Action Id) adds a button; clicks arrive in **On Top Bar Button Clicked** with
  that Action Id, so one handler can serve several buttons.
- **Add Top Bar Toggle** (icon, tooltip, Action Id, initially on) adds an on/off button. Clicks flip it and fire
  **On Top Bar Toggle Changed** (Action Id, is on). **Set Top Bar Toggle State** changes it without firing the event;
  **Is Top Bar Toggle On** reads it.

All top bar buttons share one width (`Style.TopBarButtonWidthFraction`). Example from the demo: a pin toggle on every
window that calls **Set Allow Resize** ("Lock size").

## Docking

| Mode | Where | The user can |
|------|-------|--------------|
| `Floating` | anywhere | drag from the top bar, resize from every edge and corner |
| `FillWidth` | full canvas width at its own height | drag vertically, resize top and bottom |
| `DockBottom` | full width, at the bottom | resize from the top edge; drag the top bar away to float it |
| `DockTop` | full width, at the top | resize from the bottom edge; drag away to float |
| `DockLeft` | left edge, at its own top / width / height | drag vertically, resize right / top / bottom; drag sideways to float |
| `DockRight` | right edge | as DockLeft, mirrored |

**Drag to dock.** Set `bCanDragDockLeft / Right / Bottom / Top` (all off by default). While dragging a window near an
allowed edge (`DockSnapDistance`, 24) an amber preview shows where it will go; releasing docks it. Near a corner the
side wins over the band.

**Tear off.** Dragging a docked window's top bar `UndockDragDistance` (40) away from its edge floats it again, with
the grabbed point kept under the cursor.

**Dock button.** `bShowDockButton` / **Set Show Dock Button** adds a top bar button: a floating window docks at the
edge it was last docked to; a docked window returns to the rectangle it had before. If that edge is full, the button
does nothing.

**Side columns.** Windows docked on the same side stack and never overlap. A docked side window is at most
`MaxDockedWidthFraction` (0.5) of the canvas wide.

**Bands (top and bottom).** By default a band spans the full width and **owns the corners**: when it docks or grows,
side windows move out of its way (shrinking to their `MinSize` only if needed). Per window and per edge you can
instead let a band fit **between** the side windows: set `TopBandWidth` / `BottomBandWidth` to `BetweenSides`. Such a
band follows the side windows as they dock, move, resize, close or float.

After changing a band width rule, or showing / hiding docked windows from your own code, call
**Refresh Docked Layout**.

**From code.** **Toggle Dock** acts like the dock button and follows all the rules above. **Set Dock Mode** sets the
mode directly and does *not* apply the stacking / band rules; use it for the initial placement.

**Framing the 3D view.** **Get Docked Insets** returns how much of each screen edge is covered by docked windows,
e.g. to centre a camera in what is left. It counts the visible docked windows of the world and assumes their canvas
fills the viewport.

## Saving and restoring layouts

- **Get Window Layout** returns an `FWindowFrameLayout`: dock mode, offsets, and the rectangles the dock button and
  maximize restore. It is plain data. `Offsets` are the canvas slot's offsets as the dock mode reads them: Floating /
  DockLeft = left, top, width, height; DockRight = gap to the right edge (negative), top, width, height; FillWidth /
  DockTop = left margin, top, right margin, height; DockBottom = left margin, gap above the bottom (negative), right
  margin, height.
- **Set Window Layout** puts one back (kept inside the canvas). It does not fire the layout event.
- **On Window Layout Changed** (Window) fires once at the end of every user gesture: move, resize, dock, undock,
  maximize, or another window's gesture making room. One handler can serve all windows.

Blueprint: store layouts in a **SaveGame** (for example a Map of window id to layout). C++: the struct round-trips
through `FJsonObjectConverter`. The demo shows both.

## Default host: opening windows from anywhere

Sometimes code that cannot see your HUD (another system, a plugin's panel) needs to open a window. Register the HUD's
canvas once per world:

- Blueprint: **Set Default Host** (Canvas, Frame Class, Style Window). *Style Window* is an optional event that runs on
  every window opened through the host, so those windows look like the rest.
- C++: `UWindowFrameBase::SetDefaultHost(World, Canvas, FrameClass, [](UWindowFrameBase* Window) { ... });`

Then anything in that world calls **Spawn Hosted Window** (Content, Title, Position, Size); it returns null when the
world has no host. Call **Clear Default Host** when the HUD goes away (Event Destruct / EndPlay).

**Get Plugin Support URL** returns the support link from the plugin's descriptor, handy for a "report a bug" button.

## Reference

Events (all Blueprint-assignable): `On Window Layout Changed`, `On Close Requested`, `On Top Bar Button Clicked`,
`On Top Bar Toggle Changed`.

Static functions: `Spawn Window`, `Set Default Host`, `Clear Default Host`, `Spawn Hosted Window`,
`Get Docked Insets`, `Get Plugin Support URL`.

The skin `WBP_WindowFrame` is a normal Widget Blueprint bound to `UWindowFrameBase`. You can duplicate it and restyle
the layout; keep the named widgets it binds.

## Limits

- Windows live on a UMG Canvas Panel inside the game viewport; they are not OS windows and cannot leave the game
  window.
- No tabbed docking and no splitters between docked windows.
- Two bands on the same edge overlap rather than stack.

## The demo project

A separate companion project (not part of the plugin) has three levels:

- **`L_WindowFrameQuickStart`**: the shortest start, in **Blueprint** (`Content/Demo/QuickStart`). One Event Construct
  opens three windows: a floating one, one docked left, and one with cut corners and a subtitle. Its window classes
  (`WBP_QuickWindow`, `WBP_QuickWindowCut`) are children of the plugin's skin that only change defaults (drag docking
  on every edge; `Style.RenderMode`).
- **`L_WindowFrameDemo`**: the demo UI written in **C++** (`WindowFrameDemoHUD`).
- **`L_WindowFrameDemo_BP`**: the same UI built entirely in **Blueprint** (`Content/Demo/BP`), screen for screen.

The two demo levels open a small editor-like layout over a 3D stage: Outliner and Details docked left, Window style docked right, a
Log band at the bottom with Save / Load / Reset, a floating Windows panel (show / hide windows, docking settings), and
Help and "Bugs & wishes" windows opened through the default host. Pick the cube or sphere in the Outliner or in the
scene and edit it in Details.

Blueprint demo map, for finding your way around:

| Asset | Shows |
|-------|-------|
| `BP_DemoGameMode`, `BP_DemoPlayerController` | camera, cursor, input mode, adding the HUD |
| `WBP_DemoHUD` | spawning every window, styling, docking settings, Save / Load / Reset, picking, default host |
| `Windows/WBP_*` | one Widget Blueprint per window's content |
| `Rows/WBP_*` | reusable rows (slider, check box, text button, colour swatches, log line, outliner row) |
| `BP_DemoLayoutSave` | layouts in a SaveGame |

## Support

- Questions: the comments on the [Fab page](https://www.fab.com/listings/652305c5-ed45-4f9f-bbd4-6d7576bbc42c).
- Bugs and requests: [GitHub Issues](https://github.com/ApexaGames/WindowFrame/issues). Please include the engine version and the steps to reproduce.
