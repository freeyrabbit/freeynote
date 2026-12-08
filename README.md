# FreeyNote website

This folder contains a static website for FreeyNote, built with plain HTML, CSS and a small amount of JavaScript. The packages and source codes of FreeyNote is available in "download".

## Website Files

- `index.html` — page content and structure
- `style.css` — layout, typography, colours and responsive styling
- `script.js` — mobile navigation and automatic copyright year
- `assets/icon.png` — supplied FreeyNote icon
- `assets/screenshots/` — supplied application screenshots

# FreeyNote

A free, native presentation app inspired by Keynote, made with physicists in mind. Built with Python, GTK 4 and
libadwaita, for Linux (Debian, Ubuntu, Fedora, Arch), Windows and macOS.

FreeyNote was called Freenote in versions 0.3 to 0.5, and Podium before that.

## Install

| System | File | How |
|---|---|---|
| Debian 13+, Ubuntu 24.04+ (and Linux Mint 22, Pop!_OS 24.04 …) | `freeynote_0.9.4_all.deb` | `sudo apt install ./freeynote_0.9.4_all.deb` |
| Fedora 40+ | `freeynote-0.9.4-1.noarch.rpm` | `sudo dnf install ./freeynote-0.9.4-1.noarch.rpm` |
| Arch Linux (and Manjaro, EndeavourOS) | `freeynote-0.9.4-1-any.pkg.tar.zst` | `sudo pacman -U freeynote-0.9.4-1-any.pkg.tar.zst` |
| Windows 10/11 (64-bit) | `FreeyNote-0.9.4-Setup-x64.exe` | run the installer (or unzip the portable `.zip`) |
| macOS 11+ | `FreeyNote-0.9.4-macOS-AppleSilicon.dmg` / `-Intel.dmg` | open it and drag FreeyNote to Applications |
| Any other Linux, or from source | `freeynote-0.9.4.tar.xz` | install the dependencies, then `python3 -m freeynote` (see *Run from source*) |

Details for each system are in the sections [Run from source](#run-from-source), [Fedora](#fedora),
[Arch Linux](#arch-linux), [macOS](#macos) and [Windows](#windows) below.

## Features (v0.9)

**Editing**

- Eight built-in themes (Midnight, Paper, Aurora, Sunrise, Graphite, Editorial, Mint, Noir) and seven layouts.
- Theme styles stay live: switching the theme restyles every title and body that you haven't overridden.
- Text boxes, nine shapes and images. Images can use a rounded or circle mask, plus soft shadows.
- Selection handles, aspect-locked resizing (Shift) and yellow smart guides that snap to the slide and other objects (hold Alt to turn snapping off).
- Inline text editing (double-click or Enter), bullets, shrink-to-fit text, and line spacing.
- Format, Animate and Document inspector tabs, plus presenter notes under the canvas.
- Slide navigator with drag-to-reorder, skip slide, duplicate and a context menu.
- Undo/redo, copy/paste, duplicate, layering, nudging, and drag-and-drop of image files.
- **Rich text in one box:** while editing, select some words and make them bold, italic, underlined, struck through, superscript or subscript, or change their font, size, color or highlight. Use Ctrl+B / Ctrl+I / Ctrl+U, Ctrl+Shift+Plus / Ctrl+= or the Format panel, which follows the selection. With nothing selected, the change applies to what you type next. Formatting works alongside `$…$` math (an equation takes its run's color and size), and it survives Magic Move, PDF and PowerPoint export and import.
- **Grouping:** Ctrl+G groups the selection and Ctrl+Shift+G ungroups it (also in the right-click menu and the Format panel). Groups can be nested. Clicking selects the whole group; clicking it again selects one object inside, and Esc steps back out. Double-click edits text inside a group directly. You can move, resize (the corners keep proportions and text scales with the group), rotate, flip, lock, reorder, duplicate, copy and animate groups as one object, and groups can have their own builds and looping motion. Groups are saved, and PowerPoint export and import keep them as group shapes.
- **Clicks never nudge:** an object only moves once the pointer travels a few pixels, so a click (even with a shaky trackpad) never shifts or snaps it, and it adds no undo step.
- **Locking:** press Ctrl+L, or use the right-click menu or Format → Arrange → Lock, to fix an object in place. Locked objects show a padlock when selected. You can still select, copy and animate them, but you can't move, resize, nudge, edit, restyle, reorder or delete them. Dragging across a locked background draws a selection rectangle, so you can select the objects on top of it. Unlock with Ctrl+Alt+L, the Unlock button, or Unlock All on Slide. Locks are saved, and PowerPoint export and import keep them.

**Rotate, flip and style** (new in 0.9)

- **Rotation handle:** drag the round handle above any selected object, figure or group to turn it; it settles on 0°, 90°, 180° and 270°, Shift snaps to 15°, and the angle shows while you drag.
- **Every object turns** (0.9.1): propagators, arrows and other lines have their own round handle beside the middle of the line (kept clear of the label, coils and bulge) and turn about their middle; the angle box shows and sets a line's direction. Select several objects and one grip above the selection turns them all together about their common centre. A line turned on its own comes loose from the objects it was attached to; lines turned together with their objects stay attached. Magic Move swings turned lines round instead of squashing them.
- **Rotate and Flip** at the top of the Format panel: an angle box, Rotate 90° Left/Right (Ctrl+[ and Ctrl+]) and Flip Horizontally/Vertically (Ctrl+Alt+H, Ctrl+Alt+V), also in the right-click menu. Works on shapes, text boxes, pictures, Feynman diagrams and every other figure, lines and whole groups. Text and figure labels stay readable when flipped.
- **Fills:** Color, **Linear Gradient** (2 or 3 colours, angle, reverse, ten presets such as Sunset, Ocean, Aurora and Plasma), **Radial Gradient** (centre and size) or **Pattern** (stripes, hatch, cross hatch, grid, dots, checkerboard, waves, bricks, zigzag, with colour, size and angle), plus **Fill Opacity** separate from the object's opacity.
- **Borders:** solid, dashed, dotted or dash-dot, any width and colour.
- **Shadow and Reflection:** shadow colour, opacity, blur, distance and direction, and a Keynote-style reflection fading out below shapes, pictures and figures.
- Gradients, shadows and reflections glide during Magic Move and are kept by PowerPoint export and import (gradient and pattern fills, dashed borders, shadows, reflections and flips).
- The toolbar and Format panel icons now follow the light and dark styles, so they are clearly visible in dark mode.

**Slide size**

- Document tab → Slide Size, or menu → Slide Size…: Widescreen 16:9, Standard 4:3, 16:10, 21:9, Square, Portrait 9:16 and 4:5, A4 and Letter (landscape or portrait), or a custom size in pixels.
- When you change the size, choose how existing objects adapt:
  - **Rearrange** lays out titles and text again for the new shape and scales other objects to fit.
  - **Scale to Fit** resizes everything together.
  - **Stretch** fills the new shape, which may distort objects.
  - **Keep Sizes** leaves objects as they are, centred.
- New presentations can pick a size in the theme chooser. A4 and Letter decks export to real paper-size PDFs, and PowerPoint export keeps the size (4:3 becomes 10 × 7.5 in).

**Shape library** (toolbar shapes button, Ctrl+Shift+K)

- **Shapes:** about 2,900 one-color vector silhouettes in 16 categories (People, Animals, Nature & Weather, Food, Transport, Science & Math, Sports, Health, Music, Objects...). You can recolor them, add borders and shadows, put text on them, flip them and morph them with Magic Move. They export to PowerPoint as editable vector shapes.
- **Illustrations:** about 1,300 colorful flat illustrations of people, animals, food, travel, activities and objects (Microsoft Fluent Emoji), drawn as vectors.
- There's a search box, and Format → Change… swaps a silhouette while keeping its size and place.

**Animations**

- **Build In:** Appear, Dissolve, Fly In, Pop, Drop & Bounce, Zoom In, Rise Up, Spin In.
- **Action:** Move (by X/Y), Jump, Spin, Pulse, Shake, Turn Around.
- **Build Out:** Disappear, Dissolve, Fly Out, Shrink, Fall Away, Zoom Out, Spin Out.
- Each build starts On Click, With Previous or After Previous, with its own duration and delay. Reorder them in Animate → Build Order. The canvas shows numbered badges while the Animate tab is open.
- **Looping motion** runs while the slide is shown: Walk or Hop Back and Forth (the figure turns around at each end; set which way it faces), Bounce, Float, Wiggle, Swing, Spin, Pulse and Fly Around, with speed and amount controls.
- Preview Animations plays everything on the canvas. In the slideshow, each click runs the next build. The presenter display shows how many builds are left, and Magic Move uses each slide's state before and after its builds.

**Quantum physics** (shapes button → Quantum categories)

- **Editable figures**, changed in the Format panel and drawn as vectors:
  - **Bloch sphere:** set θ and φ, or click |0⟩ |1⟩ |+⟩ |−⟩ |+i⟩ |−i⟩. You can show kets or x/y/z labels, projection lines and θ/φ angle marks, and pick vector and sphere colors. Duplicate the slide, change θ/φ, and Magic Move rotates the vector along the sphere.
  - **Quantum circuit:** double-click to edit it as text, one line per qubit, for example `|0>: H @ M` / `|0>: - + M`.
    - Symbols: gates (any LaTeX name, `{R_y(\theta)}`), `@` control, `o` open control, `+` CNOT target, `x` SWAP, `M` measurement (classical wire after it), `|` barrier, `=` classical wire, `U:2` multi-qubit gate.
    - Templates: Bell pair, GHZ, teleportation, QFT, phase estimation, variational ansatz.
  - **Wavefunctions:** harmonic oscillator, particle in a box, Gaussian wave packet, double well and tunneling barrier. Choose ψ or |ψ|², the potential, energy levels, and all states or just state n.
- **58 line-art symbols** in any color:
  - Circuits: measurement meter, H/X/Y/Z/S/T/U gates, CNOT, Toffoli, CZ, controlled-U, SWAP, controls, wires, barrier, channel, Bell-pair source.
  - Quantum information: spins and spin chain, qubit, Bloch icon, entangled pair, density matrix, MPS/PEPS tensor networks.
  - Atoms and potentials: atom, two-level and Λ systems, energy ladder, potentials, wave packet.
  - Optics and hardware: photon, laser, beam splitter, mirror, detector, polarizer, Mach–Zehnder, optical cavity, double slit, Stern–Gerlach, Feynman vertex, trapped ions, Josephson junction, transmon.

**Condensed matter physics** (shapes button → Condensed Matter categories)

- **Editable figures:**
  - **Lattices:** square, triangular, honeycomb (graphene), kagome, Lieb, checkerboard, chain and two-leg ladder. You can show the unit cell, lattice vectors a₁ a₂, sublattice colors, and nearest and next-nearest bonds.
  - **Spin textures** on any lattice: ferromagnet, Néel and stripe antiferromagnets, 120° order, spin spiral (set the pitch), domain wall, skyrmion, valence-bond singlets and paramagnet. Magic Move turns the spins from one order into another.
  - **Crystal structures:** simple, body-centred and face-centred cubic, diamond, zinc blende, rock salt, CsCl, perovskite ABO₃ and HCP. Turn and tilt them, repeat cells, and show bonds and axes; Magic Move spins the crystal.
  - **Topological chains:** SSH with edge states, Kitaev chain with Majorana modes, and the AKLT chain.
  - **Discrete time crystal:** π pulses with an error ε, spins flipping every period over time, and the period-doubled ⟨σᶻ⟩ with its 2T response. Switch off "Interactions (MBL)" and the same picture shows the spins dephasing instead; Magic Move animates between the two.
- **Symbols** in any color for crystals and defects, spins and magnetism, topology and many-body physics: Hall bar, Josephson junction, SQUID, quantum dot, STM tip, phonons, Cooper pairs, vortices, Fermi sea, Brillouin zone, moiré, Feynman diagrams and more.

**Feynman diagrams three ways** (new in 0.8)

- **Propagators on their own:** shapes button → *Propagators & Lines*, or the line button → *Propagators and Line Types*. Fermion, antifermion, Majorana, photon, W, Z, gluon, Higgs/scalar, charged scalar, ghost, graviton, photino/gaugino, gluino, heavy (double) line, photon with a momentum arrow, fermion/gluon/photon arcs, plus springs, zigzags, square waves, sawtooth, dotted, dashed and dash-dot lines. They behave like any line: drag the ends, bend them with the middle handle, recolour them, and drop an end on a **vertex** (dot, blob, counterterm, mass insertion, box) so it stays attached when you move the vertex. Format → Line sets the propagator type, pattern size, flow arrow, momentum arrow and a LaTeX label. They stay editable through PowerPoint export and import.
- **From a process:** line button → *Feynman Diagrams from a Process…* (or shapes → *Diagrams from Text*). Type `e+ e- > mu+ mu-` like in MadGraph and every tree-level Standard Model diagram appears (s, t and u channels, decays such as `t > b e+ ve`, contact terms, loop-induced `g g > H`). `/ Z H` leaves particles out of the internal lines and `> W+ >` keeps only diagrams through a W⁺. Click the ones you want and Insert: they are laid out in a grid with captions (“t-channel γ”), as ordinary editable Feynman figures. The Feynman editor's *From Process…* button replaces the diagram you are editing.
- **Written as text:** double-click a diagram to edit its points and lines, or use a **TikZ / tikz-feynman picture** (compiled with your LaTeX, kept as a vector picture so the deck opens anywhere).

**Other diagrams from text**

- **Energy-level diagrams:** `g: |g\rangle 0`, `e: |e\rangle 1.6`, `g -> e : \Omega` (laser), `e ~> g : \Gamma` (decay), dashed and two-way arrows, detuning, columns and an energy axis; templates for two-level, Λ, V, ladder, Raman, four-level laser, Zeeman and optical pumping.
- **Flowcharts:** `Laser -> Beam splitter -> Detector A : transmitted`, box shapes and colours, `..>` dashed, `~>` wavy, `<->`, `=>` and directions. They become ordinary boxes and attached arrows in one group; select the group and Format → *Edit Text…* to rebuild it.

**Slides**

- **Aspect-ratio sliders** (Document tab → Aspect Ratio): drag *Width* and *Height* (1 to 32) and the slides reshape live while objects adapt (Rearrange, Scale to Fit, Stretch or Keep Sizes). Values settle on whole numbers, quick buttons give 16:9, 4:3, 1:1 and 9:16, ↻ swaps width and height, and one undo restores the old shape.
- **Import Pictures as Slides** (main menu, or the + Slide menu): choose many pictures (PNG, JPG, GIF, WebP, SVG, TIFF) or PDFs and each becomes its own slide, sorted by file name (photo2 before photo10). Fit the whole picture, fill the slide (cropping the edges) or keep a margin, and optionally use the file name as the slide title. Each PDF page becomes a vector slide, so a Beamer PDF can come in as slides.

**High-energy physics** (shapes button → Feynman Diagrams, High-Energy Physics)

- **Editable Feynman diagrams** written as text with a live preview (double-click to edit): points `a (0, 0) dot` and lines `a b photon` with optional labels, `bend=`, `mom=` (momentum arrows) and `side=`. Propagators: fermion and antifermion (arrows), plain/Majorana, photon/W/Z (wavy), gluon (curly), scalar/Higgs (dashed), charged scalar, ghost (dotted), graviton (double wavy) and double lines; vertices as dots, blobs, crosses or boxes; loops and self-energies. 21 templates: s/t/u channels, Bhabha, Møller, Compton, vertex correction, vacuum polarization, self-energy, box (K⁰ mixing), penguin, gluon fusion → H, Drell–Yan, β and muon decay, ladder, H → γγ, three-gluon vertex, sunset, tadpole and an effective vertex. Colour by particle type, and Magic Move morphs between diagrams with the same topology.
- **HEP figures:** Standard Model table (highlight a family or the bosons), Higgs "Mexican hat" potential (turn, tilt, μ²), CKM unitarity triangle (ρ̄, η̄), a detector cross-section (tracker, calorimeters, muon system, with tracks), plus data plots for running couplings and Brazil-band exclusion limits.

**Other fields** (shapes button → Physics Figures and the symbol categories)

- **General relativity:** Penrose diagrams (Minkowski, Schwarzschild, de Sitter), Minkowski diagrams with a boosted frame (β), light cones; **group theory:** Young tableaux and Dynkin diagrams (A–G, any rank); **statistical mechanics:** a Landau free energy, phase diagrams (water, liquid–gas, Ising) and RG flows with fixed points; **electromagnetism:** field lines and equipotentials for charges and dipoles; **optics:** thin lenses and ray diagrams; **thermodynamics:** Carnot and other P–V cycles; **atomic physics:** hydrogen energy levels and series.
- **127 more symbols** in any colour for mechanics, electromagnetism and circuits, optics, thermodynamics, nuclear and particle physics, atoms, astrophysics and cosmology, fluids, soft matter and lab devices.

**Lines, arrows, tables and plots**

- **Lines and arrows** (toolbar line button): straight, arrow, double-headed, curved and dashed. Drag the middle handle to bend a line, Shift for 45° angles. Drop an end on an object and it becomes a **connector** that stays attached when the object moves. Ends: arrow, open arrow, dot, bar; solid, dashed or dotted.
- **Braces, brackets, callouts** and more basic shapes; **align and distribute** buttons in the Format panel; **Show Grid** and **Snap to Grid** in the main menu.
- **Tables:** type or paste CSV (or tab-separated cells from a spreadsheet), with LaTeX in any cell, a header row, stripes and alignment. They export to PowerPoint as real tables, and PowerPoint tables import as editable tables.
- **Data plots** drawn with matplotlib as vectors: points, lines, error bars, bands, steps and bars, formulas like `fn: exp(-x)*sin(5*x)`, log axes and LaTeX labels; load a CSV. Presets: data with a fit, Brazil band, running couplings, invariant-mass spectrum, CMB spectrum, Hubble law, rotation curve, black body and an order parameter.
- **Python figures:** write matplotlib code and Run; the figure is kept as a vector picture in the document, so the deck opens anywhere.
- **PDF and EPS figures** (Insert ▸ PDF or EPS Figure…, or drop the file): your plots from matplotlib, gnuplot, Mathematica or TikZ stay vector on screen, in the slideshow and in exported PDFs. EPS is converted with Ghostscript. For multi-page PDFs, choose the page in the Format panel.

**Equations (LaTeX)**

- Write `$E = mc^2$` for inline math or `$$\int_0^1 f(x)\,dx$$` for display math in any text box, including bullets, shapes and titles. The math wraps with the text, takes its color and scales with shrink-to-fit. `\$` gives a literal dollar sign, and amounts like "$5 and $10" stay plain text.
- Insert or edit an equation with the √x toolbar button or Ctrl+Shift+E. The dialog has a live preview and buttons for common symbols. Double-click an equation box to edit it.
- If `latex` and `dvisvgm` are installed, real LaTeX with amsmath and amssymb is used. Each equation compiles in the background and is stored in the `.freeynote` file, so the deck looks the same on machines without TeX. Otherwise the built-in matplotlib renderer draws the common LaTeX subset in Computer Modern.
- PDF output stays vector. In PowerPoint export, equation boxes become pictures, with the LaTeX kept in the alt text.
- **Macros for the whole deck** (Document tab → LaTeX Macros): `\newcommand`, `\renewcommand` and `\DeclareMathOperator`, plus built-in physics shortcuts `\ket` `\bra` `\braket` `\expval` `\dv` `\pdv` `\abs` `\norm` `\comm` `\Tr` `\order` and colours `\red{}` `\blue{}` `\green{}`….
- **Step-by-step equations:** wrap parts in `\step{…}`, then Animate → Equation Steps → Add Builds. Each click reveals the next part, and the layout never jumps because hidden parts keep their space.
- **Magic Move between equations:** change an equation on a duplicated slide (say `E^2 = (pc)^2 + (mc^2)^2` to `E = \sqrt{(pc)^2 + (mc^2)^2}`) and every matching symbol flies to its new place, while the rest fades.
- **Numbers and references:** `\label{eq:energy}` numbers a display equation (1), (2)… at the right margin, and `\eqref{eq:energy}` anywhere gives "(1)".

**Citations**

- Load a `.bib` file (Document tab → Bibliography, from Zotero, JabRef, INSPIRE or arXiv), then write `\cite{key}` or `\cite{a,b}` in any text box: numbered [1, 2] in order of first use, author–year, or journal style.
- Insert ▸ References Slide adds a live list of what you cited (`\printbibliography`), with long lists shrinking to fit.

**Talk tools**

- **Footer** (Document tab): Beamer-style slide numbers (7 or 7 / 20), a progress bar or navigation dots, and footer text with `{section}`, `{title}` and `{date}`; hidden on the title slide.
- **Outline slide:** a live table of contents from your Section slides (or slide titles), which updates as the talk changes.
- **Backup slides:** mark a slide as backup and it plays after the end and isn't counted in the slide numbers. **Links:** give any object a link (Format → Arrange → Link) to a slide, next/previous/first, or Return. In the show, click it to jump, then use a Return link, the presenter's ↩ Return button or Alt+← to come back.
- **In the slideshow:** L laser pointer, P pen (C changes colour, E erases), Z zoom (click to zoom into a spot, scroll to change the zoom, right-click or Esc to zoom out). Zoomed slides are redrawn as vectors, so they stay sharp.
- **PDF with builds:** one page per build step (like Beamer overlays) for presenting from a PDF viewer. **Handouts:** A4 PDFs with one slide and its notes per page, three slides with note lines, or six slides per page.

**My Library**

- Right-click any object (a figure you set up, a diagram, a logo, a group) ▸ **Add to Library…**, with a name, category and tags. It's kept in `~/.local/share/freeynote/library` for every presentation.
- Import pictures or whole folders (SVG, PNG, JPG, GIF, WebP, PDF, EPS); sub-folders become categories. Single-colour SVGs are recolourable like the built-in symbols.
- Shapes button → **My Library** shows your items by category, with search. Right-click an item to rename, re-categorise, tag or delete it. **Export My Library…** writes one `.freeynote-library` file to share with your group, and **Import a Library File…** merges one.

**Clipboard**

- Ctrl+V pastes screenshots and copied images from other apps, image files copied in the file manager, and plain text (as a new text box). Copying and pasting slide objects still works as before.
- You can drag image data from a browser onto a slide.

**Transitions**

- Magic Move: duplicate a slide, then move, resize, recolor or edit objects. Objects that match glide into their new places, and text blocks morph smoothly.
- Dissolve, Fade Through Black, Push, Move In, Reveal, Wipe, Scale and Flip, each with direction and duration settings.
- In-editor preview of the selected transition.

**Presenting**

- Fullscreen slideshow on the second display, with the presenter display on your laptop showing the current slide, the next slide, notes, a clock and a timer.
- On a single screen, "Rehearse" shows the presenter display by itself.
- Keys: → / Space / click for next, ← for previous, B / W for a black or white screen, a number then Enter to jump, R to reset the timer, L laser, P pen, Z zoom, Alt+← return from a link, Esc to end.
- Builds that reveal equation steps, links, backup slides and the footer all work in the show.

**Files**

- `.freeynote` documents: a zip file holding JSON, media and a preview image. The `application/x-freeynote` MIME type is registered. Files saved as `.freenote` or `.podium` by earlier versions still open.
- PDF export (vector, via cairo; optionally one page per build), handout PDFs, PNG slide images, and PowerPoint (.pptx) export with notes, transitions, hidden slides, links and the footer. Magic Move becomes PowerPoint **Morph**.
- PowerPoint import covers text (with per-word formatting), placeholders, shapes, theme colors, images (crop included), tables, groups (kept as groups), backgrounds, notes and transitions.

## Run from source

Unpack `freeynote-0.9.4.tar.xz`, install the dependencies for your system, then run `make run` (or
`python3 -m freeynote`) in the unpacked folder; `sudo make install` adds it to the app menu.

```sh
# Debian / Ubuntu
sudo apt install python3-gi python3-gi-cairo gir1.2-gtk-4.0 gir1.2-adw-1 \
                 python3-pil python3-lxml python3-typing-extensions python3-xlsxwriter \
                 librsvg2-common gir1.2-rsvg-2.0 python3-matplotlib fonts-inter
sudo apt install texlive-latex-base dvisvgm     # optional: full LaTeX for equations

# Fedora
sudo dnf install python3-gobject python3-cairo gtk4 libadwaita librsvg2 python3-pillow python3-lxml \
                 python3-typing-extensions python3-xlsxwriter python3-matplotlib rsms-inter-fonts
sudo dnf install texlive-latex texlive-dvisvgm 'tex(tikz.sty)'   # optional: full LaTeX for equations

# Arch Linux
sudo pacman -S python-gobject python-cairo gtk4 libadwaita librsvg python-pillow python-lxml \
               python-typing_extensions python-xlsxwriter python-matplotlib
sudo pacman -S texlive-basic texlive-latex texlive-binextra    # optional: full LaTeX for equations

make run            # or: python3 -m freeynote
```

You need GTK ≥ 4.12 and libadwaita ≥ 1.5, which means Debian 13 "trixie" or newer, Ubuntu 24.04 or newer,
Fedora 40 or newer, or a current Arch Linux.  On macOS see the MacPorts notes in the [macOS](#macos) section.

## Build the Debian package

```sh
sudo apt install debhelper dh-python python3-all
make deb            # = dpkg-buildpackage -us -uc -b
sudo apt install ../freeynote_0.9.4_all.deb
```

Before you publish the package, put a real maintainer name and email in `debian/control` and `debian/changelog`.

## Arch Linux

Install a built package with `sudo pacman -U freeynote-0.9.4-1-any.pkg.tar.zst`; pacman pulls in GTK 4,
libadwaita, PyGObject, librsvg, matplotlib and the rest.  Optional: `texlive-basic texlive-latex
texlive-binextra texlive-pictures` (LaTeX equations and TikZ), `poppler-glib` (PDF figures), `ghostscript`
(EPS figures), `inter-font` (the themes' typeface).

To build the package yourself, put `packaging/arch/PKGBUILD` next to a source tarball
`freeynote-0.9.4.tar.xz` (top folder `freeynote-0.9.4/`) and run `makepkg -si`.  `packaging/arch/.SRCINFO`
is ready for the AUR once the `url` and `source` point at a public download.

## Fedora

Install with `sudo dnf install ./freeynote-0.9.4-1.noarch.rpm` (Fedora 40 or newer).  dnf brings in GTK 4,
libadwaita, PyGObject, librsvg, matplotlib and the rest, and by default also the recommended LaTeX packages
(`texlive-latex`, `texlive-dvisvgm`, TikZ), Poppler, Ghostscript and the Inter font.  For tikz-feynman, pgfplots
and circuitikz pictures add `sudo dnf install 'tex(tikz-feynman.sty)' 'tex(pgfplots.sty)' 'tex(circuitikz.sty)'`.
Messages about a missing helper still quote the Debian command; use the dnf names above.

To build it yourself: `rpmbuild --rebuild freeynote-0.9.4-1.src.rpm`, or put `freeynote-0.9.4.tar.xz` (the same
tarball as for Arch) in `~/rpmbuild/SOURCES` and run `rpmbuild -ba packaging/fedora/freeynote.spec`.

## macOS

**Disk image (no other software needed):** open `FreeyNote-0.9.4-macOS-AppleSilicon.dmg` (M1/M2/M3/M4 Macs)
or `FreeyNote-0.9.4-macOS-Intel.dmg` (Intel Macs), drag FreeyNote to Applications and start it.  macOS 11
or newer.  The app carries its own Python 3.12, GTK 4, libadwaita, PyGObject, librsvg, matplotlib and the
Inter typeface.  The same app also comes as a `.zip`.

- The app is not signed with an Apple Developer ID nor notarized, so the first time macOS refuses to open it.
  On macOS 15 and later open it once, then click *Open Anyway* in System Settings → Privacy & Security; on
  macOS 14 and earlier Control-click the app and choose *Open*.  Or run
  `xattr -dr com.apple.quarantine /Applications/FreeyNote.app`.
- LaTeX equations and TikZ need MacTeX; EPS figures need Ghostscript.  PDF files as figures are not available
  on macOS yet.  Shortcuts use Ctrl.  Messages go to `~/Library/Logs/FreeyNote.log`.
- Uninstall: move the app to the Bin; optionally delete `~/.local/share/freeynote`,
  `~/Library/Caches/FreeyNote` and `~/Library/Logs/FreeyNote.log`.

Build both disk images on Linux with `python3 packaging/macos/build_macos.py` (needs `macholib`, `zstd`,
`genisoimage`, `glib-compile-schemas`, `zip` and access to conda.anaconda.org).  It checks that every Mach-O
file is for the right processor and finds its libraries, writes an ISO 9660/Rock Ridge image and wraps it in a
compressed UDIF disk image (`udif.py`).  To sign and notarize, run `codesign` and `notarytool` on a Mac with
a Developer ID.

**With MacPorts instead:**

```sh
sudo port install python312 py312-gobject3 py312-cairo gtk4 libadwaita librsvg adwaita-icon-theme \
     py312-matplotlib py312-Pillow py312-lxml py312-xlsxwriter py312-typing_extensions
```

GTK must use the native macOS backend: if `port installed gtk4` shows `+x11`, run
`sudo port upgrade --enforce-variants gtk4 +quartz -x11`, then rebuild the Python bindings against the new
cairo with `sudo port -s -n upgrade --force py312-cairo py312-gobject3`.  Run it from the source folder with
`/opt/local/bin/python3.12 -m freeynote`, or make an app that uses MacPorts' libraries with
`sh packaging/macos/make-macos-app.sh`.

## Windows

`FreeyNote-0.9.4-Setup-x64.exe` installs FreeyNote for the current user (no administrator rights) with a
Start-menu entry, an optional desktop shortcut and `.freeynote` file association; it appears under
Settings → Apps for uninstalling.  `FreeyNote-0.9.4-Windows-x64.zip` is the same app as a portable folder:
unzip it anywhere and start `FreeyNote.exe`.  Both bring their own Python 3.12, GTK 4, libadwaita,
PyGObject, librsvg, matplotlib and the Inter typeface (64-bit Windows 10 or 11).

- LaTeX equations and TikZ: install MiKTeX or TeX Live (they provide `latex` and `dvisvgm`); without them
  equations use the built-in renderer.  EPS figures: install Ghostscript.
- Not yet on Windows: inserting PDF files as figures or slides (Poppler's GObject bindings are missing).
- The installer is not code-signed, so SmartScreen may say "Windows protected your PC": choose
  *More info → Run anyway*.
- If the app does not start, run `FreeyNote-console.cmd` in the install folder to see messages; a log is
  kept in `%LOCALAPPDATA%\FreeyNote\freeynote.log`.

Build both on Linux with `python3 packaging/windows/build_windows.py` (needs network access to
conda.anaconda.org, `zstd`, `rsvg-convert`, ImageMagick, `glib-compile-schemas`, `mingw-w64` and `nsis`).
`packaging/condaresolve.py` picks the Windows runtime from conda-forge without installing conda and checks
every download against its published SHA-256.  Output goes to `build/windows/`.

## Tests

```sh
make unittest                                  # model, renderer, transitions, file formats, PPTX
xvfb-run -a python3 tests/gui_smoke.py /tmp/shots   # drives the real UI and takes screenshots
xvfb-run -a sh -c 'openbox & python3 tests/gui_input.py'   # real mouse/keyboard via xdotool
xvfb-run -a sh -c 'openbox & python3 tests/gui_paste_math.py /tmp/shots'  # clipboard (xclip) + equations
xvfb-run -a sh -c 'openbox & python3 tests/gui_v04.py /tmp/shots'         # sizes, shape library, animations
xvfb-run -a sh -c 'openbox & python3 tests/gui_lock.py /tmp/shots'        # locking with real mouse/keys
xvfb-run -a sh -c 'openbox & python3 tests/gui_v05.py /tmp/shots'         # quantum figures and symbols
xvfb-run -a sh -c 'openbox & python3 tests/gui_v06.py /tmp/shots'         # condensed matter figures
xvfb-run -a sh -c 'openbox & python3 tests/gui_v06_edit.py /tmp/shots'    # groups, rich text, time crystal
xvfb-run -a sh -c 'openbox & python3 tests/gui_v06_input.py'              # the same with real mouse/keys
xvfb-run -a sh -c 'openbox & python3 tests/gui_v07.py /tmp/shots'         # physics figures, talk tools, library
xvfb-run -a sh -c 'openbox & python3 tests/gui_v08.py /tmp/shots'         # propagators, processes, aspect, pictures
xvfb-run -a sh -c 'openbox & python3 tests/gui_v09.py /tmp/shots'         # rotation handle, flips, fills, dark icons
xvfb-run -a sh -c 'openbox & python3 tests/gui_v091.py /tmp/shots'        # turning propagators, lines and multi-selections
```

## Code map

| File | Purpose |
|---|---|
| `freeynote/model.py` | Document → Slide → Element data model (plain JSON) |
| `freeynote/themes.py` | Themes, text roles, layouts, re-layout |
| `freeynote/render.py` | Cairo/Pango renderer used everywhere (editor, thumbnails, show, PDF) |
| `freeynote/transitions.py` | Transition player and Magic Move matching and interpolation |
| `freeynote/canvas.py` | Editing canvas: hit-testing, handles, guides, inline rich-text editor |
| `freeynote/richtext.py` | Character runs (bold, color, size, scripts…) inside one text box |
| `freeynote/groups.py` | Groups: units, scope, z-order, group resize/rotate/flip |
| `freeynote/sidebar.py` | Slide navigator |
| `freeynote/inspector.py` | Format / Animate / Document panels |
| `freeynote/window.py` | Main window, actions, file handling, undo |
| `freeynote/presenter.py` | Slideshow and presenter display |
| `freeynote/pptx_io.py` | PowerPoint import/export |
| `freeynote/slidesize.py` | Size presets, text scale and resizing modes |
| `freeynote/animate.py` | Build timeline, effects, looping motion and posed rendering |
| `freeynote/library.py`, `shapepicker.py`, `svgpath.py` | Shape library data, picker UI and SVG path parser |
| `tools/build_shape_library.py` | Regenerates `freeynote/shapes/` from the icon packages |
| `freeynote/figures.py`, `circuitdialog.py` | Bloch sphere, quantum circuit and wavefunction figures; circuit editor |
| `freeynote/qsymbols.py` | Quantum and physics line-art symbols |
| `freeynote/cmfigures.py`, `cmsymbols.py` | Condensed matter: lattices, spins, crystals, chains, time crystal; symbols |
| `freeynote/mathrender.py` | `$…$` parsing, LaTeX (latex + dvisvgm) and built-in math engines, caching |
| `freeynote/equation.py` | Equation editor dialog |
| `freeynote/fileio.py`, `export.py` | `.freeynote` format, PDF (with builds), handout and PNG export |
| `freeynote/feynman.py` | Feynman diagram language, propagators, templates and drawing |
| `freeynote/physfigures.py`, `physdraw.py` | HEP, GR, group theory, stat mech, EM, optics and atomic figures |
| `freeynote/physsymbols.py` | Symbols for other physics fields; picker categories for the 0.7 figures |
| `freeynote/plots.py`, `tables.py` | Data plots and Python figures (matplotlib), CSV tables |
| `freeynote/specdialog.py` | Text editor with live preview for circuits, diagrams, plots, tables and scripts |
| `freeynote/connectors.py` | Lines, arrows, curves and glued connectors |
| `freeynote/eqmorph.py` | Glyph-by-glyph Magic Move between equations |
| `freeynote/citations.py`, `docenv.py` | BibTeX citations; document-wide macros, numbers and citations |
| `freeynote/talk.py` | Footer, outline and reference lists, backup slides and links |
| `freeynote/pdffig.py` | PDF and EPS figures (Poppler, Ghostscript) |
| `freeynote/mylibrary.py`, `docdialogs.py` | My Library storage; macro and bibliography editors |
| `freeynote/hints.py` | Install hints for optional helpers on Debian/Ubuntu, Arch and Windows |
| `packaging/arch/` | PKGBUILD and .SRCINFO for Arch Linux |
| `packaging/fedora/` | RPM spec file for Fedora |
| `packaging/macos/` | Self-contained FreeyNote.app and .dmg (`build_macos.py`, `udif.py`, launcher); MacPorts app maker; icon |
| `packaging/condaresolve.py` | Picks and unpacks conda-forge runtimes for Windows and macOS without conda |
| `packaging/windows/` | Windows build: conda-forge runtime resolver, launcher, `FreeyNote.exe` stub, NSIS installer |
| `freeynote/fills.py` | Gradient and pattern fills, border dashes, shadow settings and presets |
| `freeynote/patterns.py` | Wavy, curly, spring, zigzag and other line patterns for propagators and arrows |
| `freeynote/feyngen.py`, `feyndialog.py` | Tree-level Feynman diagrams from a written process; the chooser dialog |
| `freeynote/tikzfig.py`, `levels.py`, `flowchart.py` | TikZ pictures, energy-level diagrams and flowcharts from text |

## Roadmap ideas

- Motion paths drawn on the canvas, and builds exported to PowerPoint
- Zoom, rulers and a light table view
- Video and audio, and recording a narrated show
- 3D transitions using GSK transforms (Cube, Page Flip)
- Flatpak package

`vendor/pptx` is a bundled copy of python-pptx 1.0.2 (MIT). FreeyNote uses it only when the system package is missing.
