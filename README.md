# MS Dos Windowing Library

This library was written around 1990, and was inspired by Radio New Zelaland technician Phil Gibbs' C library, which did essentially the same thing.

The library creates a screen buffer and text windows can be created, layered and moved around. When a window is moved, the library rewrites the windows to the screen buffer from top to bottom, and then flushes the buffer directlt to screen memory. Back in the day, this was the fastest way to update the screen.

The library does include an option to use the BIOS to update the screen, but this is much slower (or was on 4-8 meghertz XT and AT grade PCs).

The library was used for a number of small personal projects, and should still compile and be usable. (Feedback on this welcome)

The main reason I have posted this here is for historical reference, but also so anyone can study or use it. For many years I thought the 1.44 floppy containing this code was lost, but I recently found a copy in a corner of my current machine's hard drive.

I would be happy to take pull requests for documentation, as it has been many years since a looked at this, and while the individual files have some documentation, I am a but busy these days to trawl through it all.

## Known issues

These were found by reading the source in December 2026. Nothing was assembled or run, so treat them as untested. The code has been left as it was written. It was used in real applications, but these problems could catch out anyone reusing it, and it may need some work before it builds and runs correctly.

### Bugs

- **`WnHideAll` / `WnUnHideAll`** (`WNHIDEAL.ASM`): the loop never moves to the next window, so it does not end if there is a window above the one passed in.
- **Screen edges** (`VSDISP.ASM`): windows are not clipped. A window that extends past the screen wraps or overwrites other memory.
- **`WnMake`** (`WNMAKE.ASM`): for windows larger than 80x25, the memory allocated is capped but the stored size is not, so later drawing overruns it.
- **`WnCls`** (`WNCLS.ASM`): a row count of zero clears 65,536 rows.
- **`WnChgAttr`** (`CHGATTR.ASM`): a change that runs past the bottom row writes outside the window.
- **`WnEdit`** (`WNEDIT.ASM`): Delete blanks the character instead of closing the gap, and Enter cuts the text off at the cursor.
- **`WnActivate`** (`WNACT.ASM`): calls `WnDeactivate`, but the routine is named `WnDeActivate`. A case-sensitive link would fail. `WINDOW.H` has the same mismatch.
- **BIOS screen mode** (`VSDISP.ASM`): the screen is saved as 79x24 but restored as 80x25, so it comes back skewed.

### Possible problems

- `WnEdit` appears to use Microsoft C character-type flags, while the build files are for Borland C. If so, typing some characters would misbehave.
- Several drawing routines assume `ES` points at the data segment without setting it.

### Other notes

- `SCRCORE.ASM` it looks like this unfinished work.
- `DV.ASM` duplicates `DVINIT.ASM`, `DVPAUSE.ASM` and `DVSR.ASM`.
- `DosGetFreeSpace` (`DOSFREE.ASM`) returns the current drive, not the free space. It is not in any build file either.

## DOCS

**WnInit**

this must be called first to allocate all the buffers and do the required setup.

**WINDOW \*WnMake ( int , int , int , int , v_col , v_col );**

This function creates a window at the position and size states with foreground and background colours.
The pointer that is returned can be passed to other functions to change position.

Windows can be hidden, moved, edited, and have their colours changed.

Windows can also cast a shadow on any content below.
