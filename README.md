## 📚 Delphi VCL Tips:

Welcome to **Delphi VCL Tips**, a plain-text guide with essential tips for building and improving VCL apps using Delphi. This guide includes tips based on our previous discussions to help you solve specific issues.

---
## What’s New?

- **Delphi Focus:** All content now focuses on Delphi VCL tips rather than Android.
- **Curated Content:** Expect articles, code samples, and troubleshooting tips covering everything from UI optimizations to efficient component usage.
- **Community Driven:** Contributions and feedback are welcome—feel free to open issues or submit pull requests.
## Contributing

Contributions are very welcome! Please check out the [CONTRIBUTING.md](CONTRIBUTING.md) file for details on how to get started. Whether you have a tip, a bug fix, or a documentation improvement, feel free to share it with the community.  

  
<details>
<summary>Tip1: Improving GPControls(StyleControls) Rendering Performance 🌟</summary>
 
**Author:** [MBenDelphi](https://www.facebook.com/MBen.Delphi)  
<a href="https://www.facebook.com/MBen.Delphi" target="_blank" rel="noopener noreferrer">Author: MBenDelphi</a>

**Date:** [01/Febrary/2025]

 **Problem:**  
  If you're experiencing flickering, freezing, or slow rendering when using GPControls (especially with TscGPButton or similar controls from the StyleControls library) in your Delphi applications, try these tips!.

 **Solution:**  
 After experimenting with various optimization techniques—such as:

- Enabling double buffering  
- Tweaking WM_PAINT/WM_ERASEBKGND handlers  
- Integrating Direct2D for hardware acceleration  

I discovered a **simple yet effective solution**: **Embed your GPControls on a `TIKPageViewPage` (from the `TIKPageView` IMageKit Component).**
  
## Why This Works  

- **Optimized Rendering Context:**  
  `TIKPageViewPage` is designed with an optimized drawing surface and efficient buffering. This minimizes the cost of invalidation and redraw operations.

- **Efficient Resource Management:**  
  The page view pre-allocates and manages resources better than a standard form, reducing the overhead when rendering GPControls.

- **Reduced Flicker and Overhead:**  
  Better internal strategies for handling paint messages result in a smoother, more responsive UI.
  

## How to Implement

1. **Integrate `TIKPageView` into Your Application:**  
   - Add the `TIKPageView` component to your form.

2. **Create a `TIKPageViewPage`:**  
   - Within `TIKPageView`, create a new page (i.e., a `TIKPageViewPage`).

3. **Place Your GPControls on the Page:**  
   - Move all your GPControls (e.g., `TscGPButton` and others) from the main form onto the `TIKPageViewPage`.

4. **Test the Performance:**  
   - Run your application and observe a significant reduction in flickering and freezing during dynamic operations (like form resize).
  
💡 Extra Performance Tip:
For even smoother rendering, you can host your TIKPageView inside a Direct2D accelerated panel. A great option is Françoi Piette’s [TAcceleratedPanel](https://github.com/fpiette/Direct2DDemo)
 — just drop it on your form, set it as client, and place your TIKPageView inside. The performance boost may surprise you! 🚀

⚠️ Note: Direct2D is only available on Windows 7 and later. See the Embarcadero DocWiki: [Using the Direct2D Canvas
 for details on platform support](https://docwiki.embarcadero.com/RADStudio/Athens/en/Using_the_Direct2D_Canvas).

  
## Final Thoughts

This approach has dramatically improved the rendering speed in my applications—almost like magic! If you're facing similar issues with GPControls, give this method a try and enjoy the enhanced performance.

Feel free to open an issue or submit a pull request if you have improvements or additional insights to share.

Happy coding!

https://github.com/user-attachments/assets/239d0eec-4666-4693-bec7-423902102045



## Closing Notes

We hope this tip helps you improve your Delphi VCL app development experience. Stay tuned for more tips!

Happy coding! 🚀



</details>

<details>
<summary>Tip2: Styling the System-Owned Areas (TDateTimePicker, Menus) with Vcl.Styles.Utils 🎨</summary>

**Author:** [MBenDelphi](https://www.facebook.com/MBen.Delphi)  
<a href="https://www.facebook.com/MBen.Delphi" target="_blank" rel="noopener noreferrer">Author: MBenDelphi</a>

**Date:** [23/September/2026]

**Problem:**  
Standard VCL Styles don't fully theme every native Windows control. `TDateTimePicker`'s dropdown calendar, in particular, keeps its native Windows appearance (light background, default font, generic dropdown arrow) even after `TStyleManager.TrySetStyle` is applied to the rest of the form. The same goes for popup/system menus — without hooking, they render with plain Windows theming instead of matching your dark style. This happens because Windows spawns these as separate top-level popup windows that VCL's normal owner-draw styling pipeline never touches.

## Before / After

| | Before (native theme) | After (hooked, matches app style) |
|---|---|---|
| **`TDateTimePicker` dropdown** | <img src="https://github.com/user-attachments/assets/8a5950db-041e-41ac-bbf3-1985be7456ae" width="260"/> | <img src="https://github.com/user-attachments/assets/4eeab32a-1b50-4034-8674-5bab1445b1f8" width="260"/> |
| **Tray popup menu** | <img src="https://github.com/user-attachments/assets/7c363beb-6c59-40f1-9304-508a82e6e8e0" width="260"/> | <img src="https://github.com/user-attachments/assets/0f66e652-e5b7-44f1-a83d-ff69849a5a02" width="260"/> |

**Solution:**  
The [`vcl-styles-utils`](https://github.com/RRUZ/vcl-styles-utils) library (by Rodrigo Ruz) ships hook units that extend style coverage into these native/system-owned surfaces by intercepting the relevant window procedures — but it depends on [`DDetours`](https://github.com/MahdiSafsafi/DDetours) (by Mahdi Safsafi) for the actual detouring mechanism, which is a **separate repo you need to grab on its own**; it isn't bundled with `vcl-styles-utils`.

You can either reference the units directly in your `.dpr` with an `in '...pas'` path, **or** (recommended, see next section) register the source folders once in RAD Studio's Library Path and skip the `in` clause entirely:

```pascal
program YourProjectName;

uses
  Vcl.Forms,
  Vcl.Themes,
  Vcl.Styles,
  // StylesUtils Units...
  Vcl.Styles.Utils.Menus in 'Vcl.Styles.Utils.Menus.pas',
  Vcl.Styles.UxTheme in 'Vcl.Styles.UxTheme.pas',
  Vcl.Styles.Hooks in 'Vcl.Styles.Hooks.pas',
  Vcl.Styles.Utils.Graphics in 'Vcl.Styles.Utils.Graphics.pas',
  Vcl.Styles.Utils.SysControls in 'Vcl.Styles.Utils.SysControls.pas',
  Vcl.Styles.Utils.SysStyleHook in 'Vcl.Styles.Utils.SysStyleHook.pas',
  // Delphi Detours (required dependency, separate repo)
  DDetours in 'DDetours.pas',
  InstDecode in 'InstDecode.pas',
  // your project's own units
  Main.View in 'Main.View.pas' {MainView};

{$R *.res}

begin
  Application.Initialize;
  Application.MainFormOnTaskbar := True;
  TStyleManager.TrySetStyle('Windows11 Polar Dark');
  Application.CreateForm(TMainView, MainView);
  Application.Run;
end.
```

## Dependencies

This fix relies on two separate repos, not one:

- **[vcl-styles-utils](https://github.com/RRUZ/vcl-styles-utils)** (RRUZ) — provides the `Vcl.Styles.Utils.*` hook units listed above.
- **[DDetours](https://github.com/MahdiSafsafi/DDetours)** (MahdiSafsafi) — the detouring engine those hook units depend on for `DDetours.pas` / `InstDecode.pas`. Clone/download it separately and add its source path to your project (or copy the two units alongside your `.dpr`).

Get both, put their paths on your library/search path (or reference the units directly as shown above), then build in this order:
1. `DDetours` (dependency, must compile first)
2. `vcl-styles-utils` hook units
3. Your application

## Installing via Library Path (recommended — no per-project `.dpr` unit paths needed)

Instead of hardcoding relative paths in every `.dpr`'s `uses` clause, register the source folders once in RAD Studio's **Library Path**. This makes the units resolvable from any project without copying files around.

<img src="<img width="1919" height="735" alt="image" src="https://github.com/user-attachments/assets/425c352f-cbe4-46be-85ff-fc52ca583c92" />
" width="700"/>

1. **Get both repos** and place them under a common folder, e.g.:
```
   D:\BUILD\Lib\VCL_StylesUtils\Common\                  → vcl-styles-utils source
   D:\BUILD\Lib\VCL_StylesUtils\Common\DDetours\Source\   → DDetours source
```
   (Match `vcl-styles-utils`'s own folder layout — its `Common` folder already expects a `DDetours` subfolder if you clone Detours inside it, or keep them separate as above; either works as long as the two paths below point at real `.pas` files.)

2. Open **Tools → Options → Language → Delphi → Library**.

3. At the top, switch the **Platform** dropdown to the target you're configuring — **Windows 32-bit** first.

4. Click the **`…`** button next to **Library path**, then **Add** these two entries:
```
   D:\BUILD\Lib\VCL_StylesUtils\Common
   D:\BUILD\Lib\VCL_StylesUtils\Common\DDetours\Source
```
   *(Use your own actual paths — the ones above are just an example.)*

5. Click **OK** to close the Directories dialog, then **OK** again to close Options.

6. **Switch Platform to Windows 64-bit** (top toolbar dropdown) and **repeat steps 3–5** — Library Path is set **per platform**, so Win32 and Win64 each need their own entries even if they point at the same source folders.

7. In your `.dpr`, you can now reference the units **without** the `in '...pas'` file path, since the compiler finds them via Library Path:
```pascal
   uses
     Vcl.Forms,
     Vcl.Themes,
     Vcl.Styles,
     // StylesUtils Units — resolved via Library Path, no 'in' clause needed
     Vcl.Styles.Utils.Menus,
     Vcl.Styles.UxTheme,
     Vcl.Styles.Hooks,
     Vcl.Styles.Utils.Graphics,
     Vcl.Styles.Utils.SysControls,
     Vcl.Styles.Utils.SysStyleHook,
     DDetours,
     InstDecode,
     // your project's own units
     Main.View in 'Main.View.pas' {MainView};
```
   This keeps your `.dpr` clean and portable — new projects just need the same Library Path entries, not copies of the source.

⚠️ **Gotcha:** If a path shows **greyed out** in the Directories dialog ("Greyed items denote invalid path"), the compiler will silently skip it and you'll get unresolved-unit errors at build time — double-check the folder actually contains the `.pas` files before saving.

⚠️ Both **Win32 and Win64** are supported by `vcl-styles-utils` and `DDetours`, but each platform in RAD Studio has an **independent** Library Path list — setting it for Win32 only will make Win64 builds fail with "unit not found" until you repeat the steps for that platform too.

## Why This Works

- **`Vcl.Styles.Utils.SysStyleHook`** subclasses native/system-drawn windows (like the `TDateTimePicker` dropdown) and repaints them using the active VCL Style's colors/metrics instead of the OS theme.
- **`Vcl.Styles.Hooks`** + **`Vcl.Styles.UxTheme`** intercept `UxTheme` API calls at a lower level, redirecting theme-drawing requests from Windows common controls into the VCL Styles engine.
- **`Vcl.Styles.Utils.Menus`** extends styling coverage to menu-related native drawing (popup/system menus).
- **`DDetours`/`InstDecode`** provide the underlying detouring mechanism the hook units use to intercept those native calls at runtime — without it, the hook units won't compile or link.

## How to Implement

1. Get [`vcl-styles-utils`](https://github.com/RRUZ/vcl-styles-utils) and [`DDetours`](https://github.com/MahdiSafsafi/DDetours) — two separate downloads/clones.
2. Either add the units to your `.dpr` with explicit `in '...pas'` paths, or register the source folders in Library Path as shown above — order matters either way, since some units register hooks in their `initialization` sections that later units depend on.
3. Keep `TStyleManager.TrySetStyle(...)` as your only style-loading call — the hook units activate automatically once loaded, no extra code needed in most cases.
4. Rebuild and test any native-popup controls (`TDateTimePicker`, `TMonthCalendar`, popup/system menus) across your target Windows versions.

⚠️ **Note:** This hooks into undocumented Windows behavior via detours — test thoroughly across target Windows versions (10 vs 11 render some controls differently), and be aware this can occasionally conflict with other UI-hooking libraries or accessibility tools running in-process.

⚠️ **Scope limit:** This does **not** cover the native system menu / title bar (Alt+Space, right-click on caption). That's drawn by the Windows DWM non-client area, entirely outside both VCL's owner-draw pipeline and these hooks. The only fix there is going fully borderless (`BorderStyle := bsNone`) and building a custom-drawn caption bar with your own popup menu standing in for the system menu.

## Closing Notes

We hope this tip helps you improve your Delphi VCL app development experience. Stay tuned for more tips!

Happy coding! 🚀

</details>
