# Network twin demo

A Kineviz.gl demo built on Google's public Spanner network digital twin sample (1,000 devices in 10 regions).
It shows the network as a 3D tower: the core backbone on top, then aggregation, access, and edge sites and servers.

The demo plays its scenes in order: why a twin helps, how to read the tower, switching off a router to see what goes dark, tracing a site and comparing fixes, how backups keep the network running, and how the demo maps to daily operations. `index.html` is self-contained: the graph data and the Kineviz.gl engine are bundled into it.

Open `index.html` in a browser with WebGL turned on, or view it on GitHub Pages.

## Features

### Hover spotlight
- **Hovering a device:** the device and its direct neighbours stay lit, the rest fades back, and its visible links turn pink. A pulsing ring and a callout name the device and say how many devices would go dark if it failed, with and without backups. This is adapted from the Kineviz.gl "Spotlight one author" example.
- **Outage scene, pointer off the tower:** the spotlight rests on the switched-off router(s). Only what the failure touches stays lit: the backup partner, the devices that went dark and those running on a backup.
- **Click or tap:** pins the spotlight, so it also works on touch screens. Clicking empty canvas clears it.
- **Router and partner both off:** one callout for the pair (both IDs and the combined impact), so the two labels do not stack.
- **Spin:** while the tower is spinning, it holds still as long as the pointer rests on a device, and resumes once the pointer moves off the devices or leaves the tower. If the spin is switched off with its button, it stays off.

### Find a device

- **Search:** the magnifier in the header (**Find** on wide screens, or `/`) opens a search box. Type part of an ID (`24` finds `EID_000024`), a device type or a region.
- **Results:** up to 8 matches with icon, type and region; arrow keys and Enter, or tap.
- **Picking one:** the tower stops spinning and the camera centres on the device, its record opens and the callout names it, as if it had been clicked. An open 2D tree is closed first.

### Dependency tree: what depends on a device
- **Ways in:** click a device, then choose **Show what depends on it (2D)**, either in the pill on the tower or in the device's record card.
- **Trace:** follows the uplinks (main and backup) up to **3 tiers below** the device.
- **Classification:** every traced device is classified by the twin's own reachability test, as if the picked device were switched off:
  - **red:** *depends on it*, with no other path to the core;
  - **green:** linked below it, but its **backup partner** takes over;
  - **teal:** linked below it, but a **second uplink** keeps it up;
  - **blue:** linked below it, still reached by **another path**.

  Being linked below a device is shown as connectivity, never as dependency, unless the reachability test cuts the device off.
- **Panel counts:** how many devices depend on it, how many are linked below with another path, and how many would depend on it with no backups. It also lists the device types that would be cut off.
- **No descendants:** a device with nothing below it says so plainly.

### 2D tree view
- **Layout:** the tree grows to the right, one column per tier. Every node shows the device's **icon** (the same icons as the tower key) in a disc of its state colour, with its **ID** and **type**.
- **Moving around:** the view opens at reading size and scrolls; − / + zoom it. Links never cross the labels.
- **Branches:**
  - each first-tier branch has its own background band;
  - **Jump to a branch** scrolls straight to one;
  - the panel's *Branches* list, or `[` / `]`, shows one branch on its own, and **Whole tree** or `0` goes back.
- **Each device's own tree:** next to every node, an **N below ▸** button opens that device's own tree (or the node shows *nothing below*). The same action is in a context menu, opened by right-click, long-press, the Menu key or Shift+F10. **◂ Back to …** returns to the previous tree.
- **Keyboard:** arrow keys walk the tree: ↑ / ↓ between siblings, ← to the parent, → to the first child. Enter opens the record.
- **Scroll bars and swipe hint:** vertical and horizontal scroll bars stay visible whenever the tree is bigger than the view. Each time a tree opens bigger than the view, on touch screens an animated finger shows the swipe toward the hidden part ("Swipe … for more") until the reader scrolls.

### 2D and 3D
- **See it on the 3D tower:** shows the same traced devices lit up on the tower, everything else faded. **Back to the 2D tree** returns.
- **Selection:** the selected device carries over between the two views.
- **Leaving:** **Back to the tower**, Esc or changing scene leaves the tree and restores the tower and the scene.

### Phones
- **2D view:** compact layout, with narrower columns and the *N below* button under each label. The 3D view frames the whole traced tree.
- **While a tree is open:** the bar with *Back to the tower* sits at the top of the view, and the scene's own buttons, legend and device key step aside.
- **Text panel grip:** drag the grip at the top of the text panel up for more room to read, down for more graph; double-tap resets it.
- **No double-tap zoom:** double-tapping anywhere on the page no longer zooms it; pinch zoom still works.
- **One-finger pan:** a finger that lands on a device moves the view instead of dragging the device off its tier. A quick tap on a device still selects it and opens its record.
- **Callout size:** the callout's ring, line and text are drawn at the size they are set to on high-density screens, with shorter wording, so they fit the narrow canvas.

## Data
Everything runs on **sample data**: Google's public Spanner network digital twin sample, with uplinks, backup pairs, loads and second uplinks **staged for the demo**. "Depends on it" is a result of the twin's reachability test, not a statement about any real network.

The N on a node's button counts that device's own 3-tier trace. It can be larger than what sits under it in the current tree, because many devices have more than one parent and each one is drawn under the first parent the trace reached it from.

## Origin of the dependency tree
From the review meeting "Brian/Diénert" on 15 Dec 2026 (Gemini meeting notes): after a downstream trace, show the impacted equipment as a 2D tree, so that technical staff executing work orders can read it more easily than the 3D view.
