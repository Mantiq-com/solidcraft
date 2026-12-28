# Browser command API

After the browser app starts, `window.solidcraft` controls the design open in that tab.
Calls use the same command ids, parameters, control handlers and undo history as the desktop
control channel. No separate engine or server is started.

| Call | Result |
|---|---|
| `solidcraft.request(method, params?)` | Any [control method](control-protocol.md), such as `ui.inspect`, `document.inspect` or `engine.batch` |
| `solidcraft.execute(command, params?)` | Run an engine command without opening its interactive dialog |
| `solidcraft.commands()` | Discover commands, their parameters and current enablement |
| `solidcraft.inspect(params?)` | Inspect the active document, optionally with `{measure: true}` |
| `solidcraft.readFile(path)` | The bytes of a file in the browser's virtual file system, as a `Uint8Array` |
| `solidcraft.writeFile(path, bytes)` | Put a `Uint8Array`, which may come from another window, into the browser's virtual file system at `path` |
| `solidcraft.buttons()` | The mouse buttons the app holds now, as a pointer event's `buttons` bitmask (1 primary, 2 secondary, 4 middle); returns at once, not a promise |

Every call but `buttons()` returns a promise. It resolves to the control reply's `result`, or rejects with an
`Error`. Omitted or `null` parameters become `{}`. Parameters must be JSON serializable and
at most 16 MiB of JSON. At most 256 requests may be pending; excess requests reject without
running. Requests run on the UI thread between frames. A hidden or suspended tab can delay
completion; keep it active while driving the app. A reload ends the session and its pending work.

In the browser's developer console, on an empty design:

```js
await solidcraft.commands();
await solidcraft.request("ui.home", {open: false});
await solidcraft.execute("solid.box", {
  length: 30, width: 20, height: 10, body_name: "Browser API box"
});
await solidcraft.inspect({measure: true});
await solidcraft.execute("edit.undo");
await solidcraft.execute("edit.redo");
await solidcraft.request("ui.inspect");
```

A page that embeds the app passes files in and out with `readFile` and `writeFile`: write a
file, open it with `doc.open` or `file.insert_step`, and read back what `file.save` or
`file.export` wrote to a path. Both take memory paths only, such as `/host/part.step`. Paths
under `/opfs/` and `/downloads/`, and disk paths of the form `/disk/<handle>/<name>`, are
refused, because the app stores or downloads only what its commands write there.
Memory files last until the page reloads.

```js
await solidcraft.writeFile("/host/part.step", new Uint8Array(await response.arrayBuffer()));
await solidcraft.execute("doc.open", {path: "/host/part.step"});
await solidcraft.execute("file.export", {path: "/host/part-edited.step"});
const bytes = await solidcraft.readFile("/host/part-edited.step");
```

An agent with JavaScript evaluation access to this tab can make the same calls. The API does
not register WebMCP tools or expose a network listener. Scripts executing in the page can use
the API with the page's browser permissions. File paths refer to the browser's virtual file
system, not arbitrary files on the user's computer. Native-only operations remain subject to
the browser host's limitations; this API does not grant desktop filesystem or window access.

Call `file.save` and `file.save_as` with standalone `solidcraft.execute` requests. For a file in
browser storage or on the computer, the promise settles after the host finishes writing.
The app refuses to save or export to its own files in browser storage, including
`/opfs/recovery.sc` and the copies it keeps of unsaved designs.

A design can also be saved under `/host/`, such as `/host/edited/part.sc`. It stays in memory for
the current page, and the app counts it as saved, so the page must read it with `readFile` and
store it. A saved design is a complete design file: unlike the JSON from `file.export` or
`document.export`, it can hold pictures, point clouds, render textures and plugin files. Every
other memory path, such as `/upload/`, is refused for a design, because nothing would keep it.

## A host page that keeps the designs

`?embed=editor` runs the app as an editing embed: the ribbon, browser, timeline and properties,
without the application bar or start page, and with nothing kept in the browser. A page that
frames it from the same origin reaches this API as `frame.contentWindow.solidcraft`, keeps the
designs itself and moves them with three [control methods](control-protocol.md):

```js
const app = frame.contentWindow.solidcraft;
const kept = await app.request("document.export"); // {document_id, name, revision, dirty, format: "json", text}
// ...the page stores kept.text, and says so:
await app.request("document.saved", {revision: kept.revision});
// ...and later puts it back, timeline and parameters as saved:
await app.request("document.import", {text: kept.text, name: "Bracket"});
```

The 16 MiB limit on parameters applies to `document.import`'s `text`. A design that links other
design files keeps those links as paths; the files themselves are not in `text`.

## Fork difference: design saves under `/host/`

Upstream's `design_save_route` in
[`apps/solidcraft-web/src/disk.rs`](../apps/solidcraft-web/src/disk.rs) refuses to save a design to
any memory path, so that a person never believes a design is kept when it is not. An embedding page
that keeps design files itself then has no way to get a complete one: `file.export` and
`document.export` write JSON and refuse a design that holds binary data. The fork therefore accepts
file paths under `/host/`, and only those. The unit tests in `disk.rs` and the host file scenario of
`cargo xtask web-api-test` cover it. Remove the difference when upstream offers an embedding page the
bytes of a saved design.

## Fork difference: a page hides items of the application bar

A page that saves the design itself shows its own Save button, so the one in the application bar is
a second one. Upstream offers a page only `?embed=editor`, which removes the whole bar with File, Undo
and Redo. The fork adds the control method `ui.appBar`:

```js
await app.request("ui.appBar", {hide: ["save"]});
```

The item is hidden until the page closes, and the layout the person saved stays as it is. Ctrl+S and
File › Save keep working. `ui.appBar` is in `crates/ui-egui/src/app_bar_custom.rs`, and a test in
`shell_tests.rs` covers it. Remove the difference when upstream lets a page hide single items.

### Build `host-files-10`

`host-files-10` is `host-files-9` with this method. The upstream commit and the design format are the
same, so a rollback to `host-files-9` only brings the Save button back. It was built from
`c021bef22cdba440ec08b1d3f37f0f98544f96d9` with the tools and commands of the
[`host-files-9` build](#upstream-update-of-2026-12-23).

- `solidcraft-web-0.70.0.zip` SHA-256 `00755071ff167ec82eb9583701ec28ae888f64d334079754a39b6e4dc9f77f5d`
- `solidcraft-web-8f5d9b0558872c96_bg.wasm` SHA-256 `5554662c60b1b9d4b548be7187a430b31989471db3d01493125dc174d9693e68`

`cargo xtask web-size --site dist/web` passed at 270,639,204 bytes raw and 98,101,898 bytes
compressed, with the same warning about private windows. `cargo xtask web-offline-test --site
dist/web` passed, and `cargo xtask web-api-test --site dist/web` passed with SwiftShader.

A page framed both builds from the same origin in headless Chrome with SwiftShader.
`host-files-9` refused `ui.appBar` as an unknown method. `host-files-10` hid Save, kept File, Undo
and Redo, kept Save hidden after `doc.open`, and refused to hide `file`. After the page was opened
again, the Save button was back.

`cargo xtask fast --base 26d260dd121f2f611da740fb08655622ad727e66` passed formatting and
`clippy -D warnings`, and 12,607 of 12,610 tests passed. The other three need programs at `/bin` or
`/usr/bin` that the test host does not have, and fail there on the base commit as well: the two
`agent_chat::discover::tests` that start a runtime, and
`update::tests::a_running_mcp_server_holding_the_installation_is_closed_and_a_window_is_left_alone`.

## Upstream update of 2026-12-28

The `host-files-11` candidate uses fork commit `31fcd834ed937f51524bf935cb80f808ee5fa0fa` on
[upstream main](https://github.com/tangency-labs/solidcraft/commit/24647a6a4dbe1634a59d02c69b86a94bed9b70d2)
(`24647a6a4dbe1634a59d02c69b86a94bed9b70d2`). It reports 0.76.0. The
[v0.76.0 release](https://github.com/tangency-labs/solidcraft/releases/tag/v0.76.0)
(`3aa20ac35a1bfc89460ce4aa8a596d3f2159d798`) is on a separate branch.

| Fork code | What to verify before removing it |
| --- | --- |
| Web API and host-file tests | A parent window can transfer a typed array slice, read back native and STEP files and cannot reach private storage, disk handles or downloads. Upstream commands carry JSON. |
| Browser disk | Saving under `/host/` returns the full design including pictures. Upstream still refuses memory paths for design saves. Its new `/upload/` handling stays separate. |
| App bar and control handler | A page can hide Save, Donate and Discord independently without losing the other controls. The upstream bar has no equivalent host command. |
| Offline manifest and ZIP script | Staging and installation list the same files and the archive omits Trunk's temporary lock. Upstream still includes the lock when present. |

From `apps/solidcraft-web`, run
`trunk build --release --no-default-features --features profile,mesh-convert,cadir,solidcore`
to leave usage statistics out. Run `bash packaging/web/package.sh --skip-build` from
the repository root. The candidate's checksums are

- `solidcraft-web-0.76.0.zip` SHA-256 `9831dd4b748fa2de1e135cc20549a2d635b79ed977aa3b6f073f9b53d3a6eb9b`
- `solidcraft-web-d6bff6a875a76054_bg.wasm` SHA-256 `150a842013b1cad2bd315b4d8c71f8f8c982bc6e75197b5724ac7191f2e7b58c`

The module includes the fork commit. All 11 files matched the offline manifest.
The browser checks `cargo xtask web-size --site dist/web`,
`cargo xtask web-offline-test --site dist/web` (23 scenarios) and
`cargo xtask web-api-test --site dist/web` passed. The module measures
299,766,881 bytes raw and 109,423,236 bytes with gzip. Offline installation
may fail in private Chromium windows because their cache limit is 256 MiB.

In Chrome, a same-origin parent opened, edited and saved a two-body design with a picture.
Both builds reopened each other's native and STEP files and could edit the native
parameter again. Undo, redo, the preview and protection against stale save replies
worked. An upgrade and a rollback at the same URL each started the expected version.

The comparison with `host-files-10` flagged four changes. A supplied font now
loads and becomes the active font. A missing font is still refused. The message
for a bad import changed and the open design stayed intact. The STL export used
1,278 triangles instead of 1,348. Both meshes were closed with identical bounds
and a volume of 1,698.910 cubic millimetres to three decimal places.

**Keep the original design files for rollback.** This build writes format 106 with
`rib-growth` pending. `host-files-10` reads up to 100. It warned on the test file
and preserved the picture and geometry through a save. It can rebuild a rib in
a different direction when a file uses the new growth setting.

## Upstream update of 2026-12-23

The fork tracks [upstream main at `6ceaa0cdf681152afb38a528d8a3fc5e9b6976fe`](https://github.com/tangency-labs/solidcraft/commit/6ceaa0cdf681152afb38a528d8a3fc5e9b6976fe),
which declares version 0.70.0. The latest stable release on 2026-12-23 was
[v0.70.0](https://github.com/tangency-labs/solidcraft/releases/tag/v0.70.0)
(`95b0baf0e9a8b2d2971ccb85f566b28e2ab82590`) on a separate release branch.
The fork's changes to the files below are the same lines as in `host-files-8`
(`ca1121a24aaa7cef7f9198a17cd52c9d1c1324e6`).

| Fork change | Why the browser still needs it | When to remove it |
| --- | --- | --- |
| `apps/solidcraft-web/src/api.rs` and the host-file scenario in `xtask/src/web_offline_test.rs` | Upstream's JSON commands cannot transfer binary files to and from a host frame. | Verify that the host can read and write native and STEP bytes, including a subarray from another window, without access to private storage, downloads or disk handles. |
| `apps/solidcraft-web/src/disk.rs` | Upstream refuses to save a design to any memory path. See [design saves under `/host/`](#fork-difference-design-saves-under-host). | Verify that an embedding page can get the bytes of a saved design that holds a picture. |
| `xtask/src/web_offline.rs` and `packaging/web/package.sh` | Upstream includes Trunk's `.trunk-lock` when listing the final directory. This changes the offline manifest after staging. | Verify identical manifests before and after moving the build, an archive without the lock file and offline startup. |

These commands built the `host-files-9` candidate from
`2bc670fda67846dd44fe6cf6596cd6311cc83643` with Rust 1.99.1, Trunk 0.22.3,
wasm-bindgen 0.2.129 and wasm-opt 133. The features leave out usage
statistics, and the Wasm file does not contain their endpoint.

```sh
(cd apps/solidcraft-web && trunk build --release --no-default-features --features profile,mesh-convert,cadir,solidcore)
bash packaging/web/package.sh --skip-build
```

- `solidcraft-web-0.70.0.zip` SHA-256 `b9236122e8317d019c9bd2670424705bfe9502766642617893e7f8b35637b4e3`
- `solidcraft-web-950936f93a8ac522_bg.wasm` SHA-256 `f5b6f4d241f6e6477ec1fd2291646d5894537a04dc41c5a8bbb13600d0485e41`

`cargo xtask web-size --site dist/web` passed at 270,642,578 bytes raw and
98,108,343 bytes compressed. It warned that the Wasm file reaches Chromium's
cache limit of 256 MiB for private windows, so the offline installation can fail
there. `cargo xtask web-offline-test --site dist/web` passed all 20 scenarios,
and `cargo xtask web-api-test --site dist/web` passed with SwiftShader.

Chrome 159 ran this build and `host-files-8` through the same steps in a frame of
the same origin, with external requests blocked: a parameter, a box, a fillet and
an extruded sketch, undo and redo, a picture, two saves with an edit between, and
STEP, IGES and STL files. Stale save acknowledgements, damaged designs, private
paths and an overwrite of a read-only file were refused. The page theme's colours
were applied, but both builds refused its font: `crates/sketch/src/fonts.rs` reads
font files with `std::fs`, which finds no file in a browser.

The native format advanced from `solidcraft/92` to `solidcraft/100`. The two builds
read each other's designs with the same volumes and could still change their
parameters. `host-files-8` opens a newer design with the notice "Saved by a newer
SolidCraft (format 100, this version reads up to 92)" and keeps most of the data it
does not know. It can still build some features differently: it reads the bare
lengths of construction planes and sheet metal rules in millimetres, and ignores
reversed axes, chamfer corners and thread starts on a face. Keep the original
designs for rollback.

### Native validation on the 2026-12-23 source

`cargo xtask ci --base 6ceaa0cdf681152afb38a528d8a3fc5e9b6976fe` passed the first
16 steps through Clippy. A time limit of 50 minutes then stopped it during the
tests, so the tests and the WebAssembly check ran separately. The WebAssembly check
passed for 61 crates, and 44,571 of 44,582 tests passed.

All 11 failures reproduced on an unmodified checkout of the selected upstream
commit with the same CI profile.

- Five geometry failures appear in `tests/KNOWN_FAILING_TESTS`.
- Three tests need programs that this machine does not have where they look:
  `/bin/cat`, or `cat` on a restricted search path, at
  `crates/ui-egui/src/agent_chat/discover.rs:613` and `:1051`, and `/bin/sleep` or
  `/usr/bin/sleep` at `crates/ui-egui/src/update/tests.rs:2325`.
- Two path rendering checks failed on llvmpipe over Vulkan, at
  `crates/gpu/src/path/tests.rs` lines 926 and 5553.
- `app_geometry::tests::the_workspace_has_no_new_app_geometry` compares with the
  local `origin/main`, which is the fork's older branch.
  `cargo xtask app-geometry` passed with the merged upstream commit as its base.

## Upstream update of 2026-12-14

The fork tracks [upstream main at `dba1544d30b88baa5e99431781c3dd78ca497781`](https://github.com/tangency-labs/solidcraft/commit/dba1544d30b88baa5e99431781c3dd78ca497781).
The latest stable release on 2026-12-14 was [v0.64.0](https://github.com/tangency-labs/solidcraft/releases/tag/v0.64.0)
(`40189b920eb77d274d3266567b6ee34d5688bbdd`) on a separate release branch.
Upstream's new rename checks apply to browser storage and disk files.
Memory files still use the same virtual file system.

| Fork change | Why the browser still needs it | When to remove it |
| --- | --- | --- |
| `apps/solidcraft-web/src/api.rs` and the host-file scenario in `xtask/src/web_offline_test.rs` | Upstream's JSON commands cannot transfer binary files to and from a host frame. | Verify that the host can read and write native and STEP bytes, including a subarray from another window, without access to private storage, downloads or disk handles. |
| `xtask/src/web_offline.rs` and `packaging/web/package.sh` | Upstream includes Trunk's `.trunk-lock` when listing the final directory. This changes the offline manifest after staging. | Verify identical manifests before and after moving the build, an archive without the lock file and offline startup. |

`bash packaging/web/package.sh` built the `host-files-7` candidate from
`6b90a2a41325068315dfe7d30bbefd4ed1342880` with Rust 1.99.1, Trunk 0.22.2,
wasm-bindgen 0.2.129 and wasm-opt 133. All 11 file hashes in the offline
manifest for `0.64.0-b86b0d6bc556686c` matched the build.

- `solidcraft-web-0.64.0.zip` SHA-256 `bb58454009777af138e6feaa1658599e3e45035913920ed38926a5adfce15a25`
- `solidcraft-web-f79c4c404719be56_bg.wasm` SHA-256 `59ca786dd4fcd810c1c36a3ae2c1021a6a8a321b552ef50d11cdf476ceacf13b`

`cargo xtask web-size --site dist/web` passed at 252,303,805 bytes raw
and 88,891,443 bytes compressed. `cargo xtask web-offline-test --site dist/web`
passed all 20 scenarios.

Chrome 159 loaded the archive in a sandboxed frame with external requests
blocked. Two runs with a click inside each frame passed. Without a click,
Chrome reported a `focus-without-user-activation` policy violation on startup
in both builds. The theme, undo, redo, stale and current save acknowledgements,
invalid import, file restrictions and disposal checks passed. An attempted
overwrite of a read-only file failed and left the edit dirty. Save As kept
the original intact and the copy reopened with both bodies.

The candidate and `host-files-6` (`861b4b10eca926b2fffd6d0144bcfc9501d90703`)
read each other's native and STEP boxes at 1,000 mm³. The native format
advanced from `solidcraft/88` to `solidcraft/92`. Keep the original designs
for rollback. An older reader can space copies differently on a curved path,
put a flipped offset on the other side or fail to extend two faces to meet.

The standalone `cargo xtask web-api-test --site dist/web` passed with
Chrome using SwiftShader, including STEP transfer, the CAD worker and
restoring the view after reopening. With default headless settings the
page reported no WebGPU or WebGL2 backend. Both the full check and its
`--smoke` startup probe timed out in that configuration.

### Native validation on the 2026-12-14 source

`cargo xtask ci --base dba1544d30b88baa5e99431781c3dd78ca497781`
passed the first 16 steps through Clippy, the doc tests and the WebAssembly
check of 59 crates. Step 17 failed with 38,962 of 38,981 tests passing.
The offline manifest test passed. The separate offline run above covers
the last step.

All 19 failures reproduced at the same source locations on an unmodified
checkout of the selected upstream commit with the same CI profile.

- Nine geometry failures appear in `tests/KNOWN_FAILING_TESTS`.
- The runtime probes at `crates/ui-egui/src/agent_chat/discover.rs:613`
  and `:1051` need `/bin/cat` or `cat` on the test's restricted search
  path. Neither was available.
- Seven path rendering checks failed on llvmpipe over Vulkan, at
  `crates/gpu/src/path/tests.rs` lines 1933, 3484, 5542, 7153 and 7268
  and `crates/gpu/src/path/optical_media_tests.rs` lines 76 and 235.
  At line 765 a GPU submission timed out. That test process stayed alive
  after the error and required SIGTERM on both checkouts. Both runs
  counted it as a failure.

## Upstream update of 2026-12-11

The fork merges [upstream `main` at `17ba9e9b98fcfbf75e4b5810364cddc29fbab70f`](https://github.com/tangency-labs/solidcraft/commit/17ba9e9b98fcfbf75e4b5810364cddc29fbab70f),
retrieved on 2026-12-11 at 02:56 UTC. The previous fork build, `host-files-5`
(`d98840316720f8b5290228dea69e893a08ceb123`), merged upstream `main` at
`b88471d99479160f38f1a03433fa22d162006e48`. The latest stable release is
[v0.60.2](https://github.com/tangency-labs/solidcraft/releases/tag/v0.60.2)
(`f4a4d76596666b3144334aeb2e45bb6025b3a83d`), on a separate release branch;
the selected `main` commit also declares `0.60.2`. The fork continues to track
upstream `main`. The merge applied without conflicts.

Both fork differences remain necessary. At the selected commit, upstream's
[browser API](https://github.com/tangency-labs/solidcraft/blob/17ba9e9b98fcfbf75e4b5810364cddc29fbab70f/apps/solidcraft-web/src/api.rs)
still has no `readFile` or `writeFile`, and neither `xtask/src/web_offline.rs`
nor `packaging/web/package.sh` leaves out Trunk's `.trunk-lock`. The methods
still build on the browser `vfs::read` and `vfs::insert` and on `disk::route`,
whose signatures are unchanged. Upstream's new acknowledgement snapshots in
`crates/io/src/vfs.rs` apply to writes that the host page stores (private
storage and disk paths), not to the memory paths these methods accept.

### Build of the 2026-12-11 archive

The repository pins Rust 1.99.1 (`rust-toolchain.toml`). The build and the
checks below used Rust `1.99.1 (58cf8f9c3 2026-10-13)` with Cargo `1.99.0`,
Trunk `0.22.2`, wasm-bindgen `0.2.129` (from `Cargo.lock`) and `wasm-opt`
version 133. `bash packaging/web/package.sh` built
`solidcraft-web-0.60.2.zip` from `861b4b10eca926b2fffd6d0144bcfc9501d90703`.
The archive (97 MB) has SHA-256
`ad399b5431793365121cd1e7b180784bf36159331dbad2fe93579c7a9e10c54b`. It serves
`solidcraft-web-9cde32ae134c29ff_bg.wasm`, SHA-256
`4bf50b7e8d9628a6398d6cb0ed8b94fd452c7b544fc35d0b535de1f054b64725`.

On the built site, `cargo xtask web-size --site dist/web` passed: 228,795,070
raw and 81,303,198 gzip bytes, within the 256,000,000 and 90,000,000 byte
budget in `xtask/web-size-budget.toml`. `cargo xtask web-api-test --site
dist/web` passed, including the host-file scenario ("exported STEP read,
written back and opened"), and `cargo xtask web-offline-test --site dist/web`
passed all 20 scenarios.

### Native validation on the 2026-12-11 source

`cargo xtask ci --base 17ba9e9b98fcfbf75e4b5810364cddc29fbab70f` passed its
first 16 steps, including formatting, the repository checks and
`clippy -D warnings`. With a newer nightly toolchain instead of the pinned one,
`rustfmt --check` reports three unformatted upstream files in `solidcore/`;
with 1.99.1 upstream and the fork pass.

The test step ran 37,161 tests, without the heavy tests that the merge queue
runs: 37,148 passed and 13 failed, and the wasm32 check of 59 crates passed.
Ten failures are on `tests/KNOWN_FAILING_TESTS`, and one listed test did not
run. The other three failed for reasons in the test host:
`snapshot_camera::linux_software_policy_finds_opengl_llvmpipe_without_vulkan_icd`
found no software GPU adapter, and the two
`agent_chat::discover::tests` that start a runtime write helper scripts that
call `cat`, which the host does not provide at `/bin/cat` or on the test's
`PATH`. Run alone on unmodified upstream `17ba9e9` with the same toolchain,
these three failed with the same messages. None of the 13 tests is in code
that the fork changes. Because the test step failed, `cargo xtask ci` did not reach its last
step, `web-offline-test`, which passed when run on its own above.

### Browser validation on the 2026-12-11 source

Headless Chrome `158.0.8127.107` on Linux loaded the archive in a frame of a
parent page with `?embed=editor`. The content policy allowed only the page's
own origin, and every other host name failed to resolve. These checks passed:

- The host page's theme import, a 20 × 10 × 5 mm box of 1,000 mm³ and 700 mm²,
  undo and redo, refusal of a stale `document.saved` revision, an invalid
  `document.import` that left both bodies in place, and a current
  `document.saved` that cleared the dirty state.
- `readFile` of a native file and of a STEP export, `writeFile` of both from
  a typed array that another window created, at a non-zero offset, and
  reopening each with the same volume and area.
- Refusal of a missing file, of the downloads, private storage and disk paths,
  and of a string instead of bytes.
- Disposal, after which later requests were refused.

New native designs write `solidcraft/88`. The previous build, `host-files-5`
(`solidcraft/85`), opened the new native box and its STEP export with the same
volume, and the new build opened the older build's native and STEP files.
Newer geometry features may still exceed the older reader. There were no
external requests, console errors, page exceptions or missing resources.
These checks do not cover a host's storage or permissions.

## Upstream update of 2026-12-03

The fork tracks [upstream `main` at `ba0189f952e1c9165557c3a3623f53a75763655c`](https://github.com/tangency-labs/solidcraft/commit/ba0189f952e1c9165557c3a3623f53a75763655c),
retrieved on 2026-12-03. The latest stable release is
[v0.54.1](https://github.com/tangency-labs/solidcraft/releases/tag/v0.54.1)
(`c8cf30aafdb524964e11f46a48bc2ccd4009da0f`), on a separate release branch;
the selected main branch declares `0.54.0`. Upstream's browser API still
lacks direct memory-file reads and writes, so those methods and their tests
remain necessary for embedded file exchange.

The web release was built from `39580776e18992ccc9e97dd4cccf1e5c1964f57b`
with Rust `1.102.0-nightly (852931e6d 2026-12-01)`, Trunk `0.22.2`
and wasm-bindgen `0.2.129`. The package was regenerated after the offline
manifest fix in `44da1cf32860c040f2603ed4bbed216b3a4ea58e`. The archive
`solidcraft-web-0.54.0.zip` has SHA-256
`717c4159e780f715b01d411e69405e008a31fa031d8b9c1a4d0238508dc3d6fd`;
the Wasm file remained unchanged at
`662d6adaaf407210b8264340fec071b992a1056bd593d275e80039e73fedbf77`.
The offline build identity is `0.54.0-0e4c1f0e5225b3df`.

Hosted Chrome checks passed the theme import, a 1,000 mm³ box, undo/redo,
stale save acknowledgement refusal, current save acknowledgement,
invalid import refusal, native and STEP round trips, cross-window typed
arrays, memory-path refusals and disposal. No external requests, console
errors, page exceptions or missing resources were observed. New native
designs write `solidcraft/78`; the previously published `host-files-4`
(`solidcraft/70`) opened the synthetic format-78 box with the same volume,
and the new build opened that older native file and STEP file. Newer
features may exceed the older reader's preservation capabilities.

The official `web-api-test` passed. The first `web-offline-test --site
dist/web` failed before browser launch because Trunk's `.trunk-lock`
appears in the output directory after the staging hook. Regenerating
the manifest on unmodified upstream with a synthetic site reproduced
the change in file count and build identity. The new regression test
failed before the fix and passed afterwards (all six offline generator
unit tests passed). The generated manifest now excludes the lock file,
and the package omits it. The full real-site offline browser test passed
after regeneration with the fixed generator.

The new `cargo xtask web-size --site dist/web` gate remains red:
200,620,746 raw bytes and 70,837,516 gzip bytes exceed the respective
189,856,160 and 67,711,381 byte limits. The exact unmodified upstream
[Pages build](https://github.com/tangency-labs/solidcraft/actions/runs/47048505619/job/144061967661)
reported the same gate failure (202,475,820 raw and 71,623,020 gzip bytes).
The size budget is unchanged. This archive is not released or fully
qualified until the size regression is resolved or reviewed by the
maintainer.

## Previous upstream source and remaining differences

This fork integrates upstream `main` at commit
[`71df0776d10b0f14382f230d25d64225125607f4`](https://github.com/tangency-labs/solidcraft/commit/71df0776d10b0f14382f230d25d64225125607f4),
retrieved on 2026-11-26. This preserves the fork's policy of tracking upstream commits.
The latest stable release on that date is
[v0.50.0](https://github.com/tangency-labs/solidcraft/releases/tag/v0.50.0), commit
`eeb366c2ff276987a15c043d63b9072b58274703` (workspace version `0.50.0`);
the selected `main` commit includes later, unreleased changes beyond `v0.50.0`.
Upstream supplies `?embed=editor` and `document.export`, `document.import` and `document.saved`.
Those [document handlers](https://github.com/tangency-labs/solidcraft/blob/71df0776d10b0f14382f230d25d64225125607f4/crates/ui-egui/src/documents.rs)
exchange native design JSON; they do not transfer the bytes of STEP imports or exports.

| Fork difference | Required behavior | Selected upstream evidence | Action |
|---|---|---|---|
| [`apps/solidcraft-web/src/api.rs`](../apps/solidcraft-web/src/api.rs) | Transfer native and exchange-format bytes through memory paths, including arrays from an embedding window | Upstream exports command methods but no byte-transfer methods | Keep `readFile` and `writeFile` unchanged |
| [`crates/ui-kit/src/window_chrome.rs`](../crates/ui-kit/src/window_chrome.rs) | Keep a held mouse button when focus moves between the canvas and a text input | Upstream commit `0c5c824e7b` preserves tracked buttons across page-element focus changes (`release_stale_input_with_tracked_buttons`), and unchanged `web-api-test` passes | Dropped fork patch; file now matches upstream `71df0776d1` |
| [`xtask/src/web_offline_test.rs`](../xtask/src/web_offline_test.rs) | Check STEP transfer, reopening and invalid requests in the real browser app | Upstream covers native JSON exchange without the host byte bridge | Keep the existing tests unchanged |
| This document | Record the API contract, selected source and qualification limits | Upstream does not document the fork's byte bridge | Keep and update the evidence |

Upstream's [browser API](https://github.com/tangency-labs/solidcraft/blob/71df0776d10b0f14382f230d25d64225125607f4/apps/solidcraft-web/src/api.rs)
does not expose the byte bridge. Remove it when a supported upstream API transfers exchange-format
file bytes, embedding hosts use that API, and the browser test demonstrates exported bytes,
arrays from another window, reopening the transferred file and rejection of invalid requests.

### Native design compatibility

At this revision, newly saved native designs use `solidcraft/70`: `crates/doc/src/format/`
includes folded formats through `v69` plus 16 pending `.rs` changes in `crates/doc/src/format/pending/`.
[`Formats::current`](https://github.com/tangency-labs/solidcraft/blob/71df0776d10b0f14382f230d25d64225125607f4/crates/format/src/lib.rs)
therefore writes `solidcraft/70`. `document.export`'s outer `format: "json"` describes the encoding;
the design's own format number is inside `text`.

The previous published `host-files-3` revision, `7e66eb4006b04f9d463bc8631ac2f7f9b93e0320`, writes
`solidcraft/64` and includes upstream's v0.42.0+ newer-file preservation reader. In browser
checks, `host-files-3` opened a synthetic format-70 box `.sc` file cleanly with identical measured
geometry (`1,000 mm³`), and the new build opened `host-files-3`'s format-64 `.sc` file cleanly.
Keep the original native files when qualifying an upgrade, however, because designs using new
format 65–70 features remain subject to newer-file preservation limits on rollback. Older
pre-v0.42.0 builds such as `host-files-2` (`solidcraft/48`) reject higher format numbers outright.

### Qualification of the selected main revision

On 2026-11-26, on source merge `545320c78005d4097d83fe137d6a0b8b3da867fd` (whose diff from
unmodified upstream `71df0776d10b0f14382f230d25d64225125607f4` is strictly
`apps/solidcraft-web/src/api.rs`, `xtask/src/web_offline_test.rs` and this document), static,
compile and unit checks ran with the host's `rustc 1.102.0-nightly (6c709eb42 2026-11-25)`:

- `cargo fmt -p solidcraft-web -p xtask -- --check` passed (the workspace-wide `cargo xtask fmt --check`
  flagged only two unmodified upstream `solidcore` files under nightly rustfmt).
- `cargo xtask assets`, `icons`, `licences --check`, `lists`, `skills`, `layers` and `wasm`
  (35 crates) all passed.
- `cargo clippy --no-deps -p solidcraft-web --all-targets -- -D warnings`,
  `cargo clippy --no-deps -p solidcraft-web --target wasm32-unknown-unknown -- -D warnings -A clippy::large_unopt_stack_frames`,
  `cargo clippy --no-deps -p xtask --bins -- -D warnings` and
  `cargo clippy --no-deps -p solidcraft-ui-kit --lib -- -D warnings -A recursion-depth-exceeding-limit`
  passed with zero warnings in fork-modified files (nightly 1.102 raises new lints only in
  unchanged upstream files such as `xtask/src/skills.rs`, `crates/viewport-gpu/src/capture.rs`,
  `crates/dynamics/src/math.rs`, `crates/render/src/curve_display.rs` and `apps/solidcraft-web/src/main.rs`).
- `cargo test -p solidcraft-web` passed all 70 tests; `cargo test --release -p solidcraft-ui-kit --lib window_chrome::tests::`
  passed all 26 tests (including `a_focus_move_inside_the_page_keeps_a_tracked_button_held`;
  in dev profile, unmodified upstream `solidcraft-ui-kit` hits 4 `Dropped TexturesDelta` debug
  assertions out of 587 tests, and `xtask`'s `the_workspace_has_no_new_app_geometry` diffs against
  the fork's older `origin/main` while the other 218 `xtask` tests pass). Full workspace native CI
  (`cargo xtask ci`) was not re-run under nightly 1.102 because of those unchanged-upstream nightly
  lints.

`packaging/web/package.sh` built the release browser package from committed source
`545320c78005d4097d83fe137d6a0b8b3da867fd` with `rustc 1.102.0-nightly (6c709eb42 2026-11-25)`,
Trunk 0.22.2 and wasm-bindgen 0.2.129 (removing Trunk 0.22's leftover `.trunk-lock`, running
`cargo xtask web-offline dist/web`, and re-packing with `--skip-build`). The resulting
`solidcraft-web-0.50.0.zip` (90 MB) has SHA-256
`8cd5bf6e8a5ceb8d9180c8284c03cd13d32941095c224a3f7c5d6eddd9436b80`, service-worker version
`0.50.0-8cf0bfda47e71a3e` (10 files), and serves `solidcraft-web-3e06f855d6b96ce4_bg.wasm`
(217,242,381 bytes, SHA-256 `5e8093220c4250c14668701b47257c5b3fe74e50b8651a55f1473af34e7887a2`).

All three browser gates passed against `dist/web` in headless Chrome 158:

- `cargo xtask web-offline-test --site dist/web` passed all 20 scenarios.
- `cargo xtask web-api-test --smoke --site dist/web` passed in 9.2 s (saved 30 × 20 × 10 mm box,
  6,000 mm³, and three token-correlated model frames).
- `cargo xtask web-api-test --site dist/web` passed end-to-end: mouse buttons and in-page focus
  recovery (confirming upstream `0c5c824e7b` supersedes our dropped `window_chrome.rs` patch),
  command discovery, undo/redo, error/queue limits, DXF export and dialog download, concurrent OPFS
  save, linked-design tab opening, `readFile`/`writeFile` STEP transfer and refusals, Ctrl+Tab
  handling, and M2 plate drawing creation, export and reopen.

Separate headless Chrome checks against the extracted `solidcraft-web-0.50.0.zip` archive in
`?embed=editor` under a CSP blocking external connections (zero external requests, zero console or
page errors, zero 404s) passed:

- `ui.prefs { theme_import }` with a `solidcraft-theme/1` host theme.
- A 20 × 10 × 5 mm box (1,000 mm³, 700 mm²), undo/redo, native `document.export` (`solidcraft/70`),
  revision tracking, stale `document.saved` rejection, invalid `document.import` rejection
  preserving both open bodies, and dirty-flag clearing on current revision acknowledgement.
- Native `.sc` (10,853 bytes) and STEP (9,605 bytes, `ISO-10303-21;`) round trips via `readFile`
  and cross-window `Uint8Array.subarray` with non-zero `byteOffset` in `writeFile`, reopening with
  identical measured geometry (`1,000 mm³`, `700 mm²`).
- Refusals for missing files, `/downloads/`, `/opfs/`, `/disk/<handle>/<name>` and non-`Uint8Array`
  arguments, plus disposal unloading the iframe and rejecting subsequent calls.
- Compatibility with published `host-files-3`: the new bundle opens `host-files-3`'s format-64
  `.sc` and STEP files with identical measured geometry (`1,000 mm³`), and `host-files-3` opens
  both the new bundle's STEP file and the synthetic format-70 box `.sc` file with identical
  measured geometry (`1,000 mm³`, `dirty: false`).

These synthetic checks do not qualify a consuming application's authenticated storage or
permissions.

### Previous qualification on the 2026-11-21 main revision

The following results apply to upstream `e4811010f558ebaaf2bfdc7de497bfc4d1fea8ef`
(native format `solidcraft/64`, published as `host-files-3`) and do not qualify the newer source
above.

On 2026-11-21, `cargo xtask ci` with Rust 1.99.1 on source merge
`7e66eb4006b04f9d463bc8631ac2f7f9b93e0320` passed formatting (263 files), render assets,
asset attribution (1,173 files), icon lint/status/tests, licence checks, list checks, skill
checks, layering checks, Clippy (`-D warnings`), WebAssembly checks for 34 crates and doc
tests. All 55 `solidcraft-web` tests and all 465 `solidcraft-ui-kit` tests passed. Out of
122 native test binaries, 119 passed (including crates whose only failures are recorded in
`tests/KNOWN_FAILING_TESTS`), and three binaries unchanged from upstream reported 19
unlisted failures under high concurrency (123 concurrent commands):

- `solidcraft-ui-egui` (6,600 passed, 6 failed): two `agent_chat::discover::tests` fixtures
  requiring `/bin/cat` or `cat` in a minimal `PATH` (absent on NixOS), two
  `apply_off_thread_tests` cases, `history_off_thread_tests::design_notifications_run_on_the_command_worker_and_return_panel_data`,
  and `prefs::tests::heal_tolerance_defects_is_on_by_default_and_reaches_the_kernel`.
- `solidcraft-doc` (1,182 passed, 3 failed):
  `eval::cost_tests::a_sketch_on_a_fixed_plane_costs_the_same_in_a_large_placed_design`,
  `tests::a_sketch_line_added_and_deleted_restores_the_extrude`, and
  `tests::results_kept_ahead_outlive_the_cache`.
- `solidcraft-engine` (6,878 passed, 19 failed: 9 recorded in `tests/KNOWN_FAILING_TESTS`
  and 10 unlisted): `cmd::component_link::tests::recovered_relative_links_keep_their_targets_after_save_as`,
  `cmd::drawing::tests::save_as_keeps_drawing_sources_through_undo_redo_and_checkpoints`,
  `cmd::file::tests::a_reused_import_has_a_folder_exactly_when_asked`,
  `cmd::render::job_tests::native_camera_queue_preparation::native_batch_retained_plan_and_completed_images_allow_a_new_ram_epoch_before_next_capture`
  (842,055,261 vs 4,678 bytes), two `plugin::tests::native::*` tests, and four
  `recovery::tests::*` tests.

Re-running all 19 unlisted failures with `--test-threads=1` on both the fork and a clean
checkout of unmodified upstream `e4811010f558ebaaf2bfdc7de497bfc4d1fea8ef` produced
identical results: 17 of 19 passed on both trees (`solidcraft-doc` 3/3, `solidcraft-engine`
10/10, `solidcraft-ui-egui` 4/6), and only the two `/bin/cat` `agent_chat::discover::tests`
fixtures failed deterministically on both trees due to the NixOS host environment. No test
assertion, input, fixture or known-failure list was changed.

`packaging/web/package.sh` built the release browser package from committed source
`7e66eb4006b04f9d463bc8631ac2f7f9b93e0320` with Rust 1.99.1, Trunk 0.22.2 and wasm-bindgen
0.2.129 (removing Trunk 0.22's leftover `.trunk-lock`, running `cargo xtask web-offline dist/web`,
and re-packing with `--skip-build`). The resulting `solidcraft-web-0.46.0.zip` (82 MB) has
SHA-256 `294172eacbf7fbfccc2e00d39fce434d93da8d7536dfbd1bdfb08cacf6a258be`, service-worker
version `0.46.0-466e231fe0e39979` (10 files), and serves `solidcraft-web-9fe12be78e7deb72_bg.wasm`.

`cargo xtask web-offline-test` passed all 20 scenarios. `cargo xtask web-api-test --site dist/web`
passed the complete mouse-button and focus-recovery section (confirming the WebAssembly
`WindowFocused` guard remains effective) and then stopped at the pre-existing upstream
`linked source opens in another tab` assertion before reaching the appended `readFile`/`writeFile`
checks; the full browser gate therefore remains red.

Separate headless Chrome checks against the extracted `solidcraft-web-0.46.0.zip` archive in
`?embed=editor` under a CSP blocking external connections (zero external requests, zero
console or page errors) passed:

- `ui.prefs { theme_import }` with a `solidcraft-theme/1` host theme.
- A 20 × 10 × 5 mm box (1,000 mm³, 700 mm², bounds `[0, 0, 0]` to `[20, 10, 5]`), native
  `document.export` (`solidcraft/64`), revision tracking, stale `document.saved` rejection,
  invalid `document.import` rejection preserving both existing bodies, and dirty-flag clearing
  on current revision acknowledgement.
- Native `.sc` (10,472 bytes) and STEP (9,607 bytes, `ISO-10303-21;`) round trips via
  `readFile` and cross-window `Uint8Array.subarray` with non-zero `byteOffset` in `writeFile`,
  reopening and re-exporting with identical measured geometry.
- Refusals for missing files, `/downloads/`, `/opfs/` and non-`Uint8Array` arguments, plus
  disposal unloading the iframe and rejecting subsequent calls.
- Compatibility with published `host-files-2`: the new bundle opens `host-files-2`'s
  format-48 `.sc` and STEP files with identical measured geometry; `host-files-2` opens the
  new bundle's STEP file with identical geometry and rejects the new format-64 `.sc` file
  (`file format 64; this version reads formats up to 48`) while preserving its open design.

These synthetic checks do not qualify a consuming application's authenticated storage or
permissions.

### Previous qualification on the 2026-11-17 main revision

The following results apply to upstream `df1537606dcb477d89f9e5ae95b2be9c9e3cb6f7`
(native format `solidcraft/58`) and do not qualify the newer source above.

On 2026-11-17, before the focus correction, `cargo xtask ci` with Rust 1.99.1
passed formatting, source checks, all 16 isolated shared-crate checks, Clippy,
the WebAssembly checks for 30 crates
and doc tests. Its 112 native test binaries completed with 16 distinct failures
across six binaries. Thirteen failures are recorded in the selected source's
[`tests/KNOWN_FAILING_TESTS`](https://github.com/tangency-labs/solidcraft/blob/df1537606dcb477d89f9e5ae95b2be9c9e3cb6f7/tests/KNOWN_FAILING_TESTS).

Two agent-discovery fixtures failed because they restrict `PATH` to `/usr/bin:/bin`
or invoke `/bin/cat` directly. Neither location supplies `cat` on the NixOS test
host. Their failing calls are in `crates/ui-egui/src/agent_chat/discover.rs` at
lines 1007 and 602. Both unchanged tests pass when their existing test binary runs
inside a temporary Nix `buildFHSEnv` with Bash and coreutils. That check isolates
the missing filesystem paths; it is not another full-suite result.
The render-memory assertion at
`crates/engine/src/cmd/render/job_tests.rs:3329` expected 4,678 admitted bytes and
observed 228,935,237. The native failure stops `cargo xtask ci` before its browser
offline stage. No test assertion, input, fixture or selection was changed.

In a clean checkout of the selected upstream commit, `cargo xtask test` also
exited with status 1. It ran all 112 native test binaries and doc tests inside
the same temporary Nix environment, with two concurrent commands and eight
test threads per binary. Its 14 distinct failures across five binaries match
the fork's remaining failures exactly: the 13 recorded failures and the same
render-memory assertion, including both byte counts. The full UI library
passed 5,844 tests, with its 22 ignored tests unchanged.

After the focus correction, a full `cargo xtask ci` run in the temporary Nix
environment completed all 112 native binaries and both side jobs, then exited
with status 1. Formatting, source checks, all 16 shared-crate checks, Clippy,
the 30-crate WebAssembly check and doc tests passed. The native suite reported
15 distinct failures across six binaries: all 14 pristine-baseline failures and
one additional display-quality failure. The 379 UI-kit tests passed, including
the existing native focus and picker-cleanup cases.

The additional assertion at `crates/ui-egui/src/apply_off_thread_tests.rs:541`
expected the dialog to be closed, but it remained open. The corrected UI library
passed 5,843 tests, failed that one test and retained its 22 ignored tests. The
current pristine baseline passed that test. The same failure was recorded for
the older pristine upstream revision below, and this test file is unchanged
between those upstream revisions. Three isolated runs of the corrected suite's
existing test binary passed; those runs do not resolve the full-suite failure.
No test assertion, input, fixture or selection was changed.

An earlier corrected CI attempt ended with status 137 during the shared-crate
checks, without a reported cause. The completed retry used eight Cargo jobs,
two concurrent test commands and eight test threads per binary. The native
failure still prevents CI from reaching its browser offline stage.

Before the focus correction, `bash packaging/web/package.sh` built the fork and a clean
checkout of the selected upstream commit successfully. Both real browser builds failed
`cargo xtask web-api-test --site dist/web` at `xtask/src/web_offline_test.rs:194`:
moving focus to the hidden text input left no button held, although the browser still
held the middle button. The fork failed in all three runs; pristine upstream failed in
its one run. The failure occurs before the gate reaches its file-transfer checks.

The shared native focus-recovery helper treated eframe's page-element focus changes
as window focus loss. The correction limits those `WindowFocused` scans to native
targets. The browser's pointer tracker still handles actual window blur, cancellation
and lost releases. Explicit picker cleanup and the native focus-recovery path remain
in place. No existing browser or native test was changed.

With that correction, all three browser-gate runs passed the complete mouse section,
including focus moving within the page and actual window blur. Each run then failed
the unchanged linked-source assertion at `xtask/src/web_offline_test.rs:316`.
The unchanged `API_TEST` body also failed there when run separately against the
pristine upstream browser build. At the assertion, `ui.documents` returned one tab
and `ui.inspect` reported `file_busy: true`; after loading completed, they returned
two tabs, the source active at index 1, and `file_busy: false`. This diagnostic does
not replace the full gate, which remains red.

The release package built with Rust 1.99.1, wasm-bindgen 0.2.129 and Trunk 0.22.1.
Its 15 Rust warnings also occur in the pristine upstream browser build; they are
in unchanged source. Trunk 0.22.1 leaves an empty `.trunk-lock` in the final site
after the post-build hook, so the offline gate initially rejected the generated
manifest. The selected upstream package had the same extra file. The release workflow
pins Trunk 0.21.14. Running `cargo xtask web-offline dist/web` on the completed site,
then `bash packaging/web/package.sh --skip-build`, regenerated the metadata through
the supported tools. No generated file was edited by hand. The real-site
`cargo xtask web-offline-test --site dist/web` then passed all its scenarios.

The resulting `solidcraft-web-0.44.0.zip` has SHA-256
`5781cfbcc13175bf65cb975a5e808e82623540e8450a28a2c25bba412e1940b3` and service-worker
build id `0.44.0-01c52b9a6cea4a53`. It was built from the production source at merge
`bdf398fdef4c14fc496c08fc5dd01661ba439803` plus the focus correction above:
`crates/ui-kit/src/window_chrome.rs` has Git blob
`92608e8e0ddc4e92298fd7c2cdc7d4cfb6ab38c1`. Its embedded About stamp says
`bdf398fde`, the base commit during the build. The archive hash and source blob
identify the corrected artifact.
Archive integrity and the packaged licence notices were checked. The artifact has
not been published or deployed.

Separate checks against that artifact in `?embed=editor` passed native SC and STEP
round trips through arrays created by the embedding window, including a subarray
with a nonzero byte offset. A 20 by 10 by 5 mm box retained its volume of 1,000 cubic
millimetres, surface area of 700 square millimetres and bounds. Native SC retained
the editable box feature and its dimensions. A stale save acknowledgement and an
invalid import were rejected; the invalid import preserved the open design. Missing
files, reserved storage paths and invalid byte arguments were rejected.
Native save/reopen and STEP export also passed in a separate same-origin iframe
whose CSP restricted network and asset requests to that origin. WebAssembly,
inline scripts and styles, and blob workers were allowed.

The current reader opened `host-files-2`'s format-48 native file and its STEP file.
The published older reader rejected the new format-58 native file and preserved
its open design. STEP exchange passed in both directions with the same measured
geometry. STEP reopened as an imported base feature, so it does not preserve the
editable native feature timeline. These synthetic checks do not qualify a consuming
application's authenticated storage or permissions.

### Historical qualification of the previous main revision

The previous integration selected upstream
[`7e0c36cf83e44a913dd7e5d3dba295bb78d52de6`](https://github.com/tangency-labs/solidcraft/commit/7e0c36cf83e44a913dd7e5d3dba295bb78d52de6),
after v0.42.0, and wrote native format 57. Its results below do not qualify the current source.
A browser check confirmed that `host-files-2` rejected a format-57 native file and
preserved its open design. STEP exchange passed in both directions for the
synthetic box described below.

With Rust 1.99.1, `cargo xtask ci` passed formatting, source and shared-crate
checks, Clippy, the WebAssembly checks for 30 crates and doc tests. Its native
suite reported 18 distinct failures across six binaries. Thirteen were in the
selected revision's `tests/KNOWN_FAILING_TESTS`.

Four additional failures also occurred when `cargo xtask test` ran the unmodified
upstream revision: two agent-discovery fixtures cannot find `cat` (one uses
`/bin/cat`), a display-quality test leaves an unexpected dialog open, and a
render-cache test reports retained bytes above its expected count. That baseline
reported the same 17 failures. A third agent-discovery test, which expected a
synthetic executable's version and received none, failed only in the fork run;
its cause remains unresolved. Tests and the known-failure list are unchanged.

The release browser package built, and `cargo xtask web-offline-test` passed.
The real-app `cargo xtask web-api-test --site dist/web` failed in all three runs
at `xtask/src/web_offline_test.rs:194`: moving focus to the hidden text input
leaves no button held, although the test expects the middle button. The mouse
handler and this assertion are unchanged from the selected upstream source.
An independent upstream browser build was not tested, and the full browser
gate remained red. No assertion was changed or skipped.

Separate checks in `?embed=editor` passed native SC and STEP round trips through
the host byte bridge. A 20 by 10 by 5 mm box retained its volume of 1,000 cubic
millimetres, surface area of 700 square millimetres, bounds and native feature
timeline. That reader opened the published bundle's native file, and
STEP files passed in both directions. A stale save acknowledgement was rejected;
an invalid import preserved the open design. Missing files, reserved storage
paths and invalid byte arguments were rejected. These synthetic checks do not
qualify authenticated storage or permissions in a consuming application.

### Historical qualification of the v0.42.0 integration

The earlier integration based on upstream commit
[`1b1e940cc48e4d1d5d01971a4be20e2e55647066`](https://github.com/tangency-labs/solidcraft/commit/1b1e940cc48e4d1d5d01971a4be20e2e55647066)
was checked with Rust 1.99.1. In that run, `cargo xtask ci` passed formatting,
source checks, Clippy, the WebAssembly checks for 30 crates and doc tests.
The native suite reported 19 failures across six test binaries. Fifteen were recorded in
[`tests/KNOWN_FAILING_TESTS` at that revision](https://github.com/tangency-labs/solidcraft/blob/1b1e940cc48e4d1d5d01971a4be20e2e55647066/tests/KNOWN_FAILING_TESTS).
Two agent discovery tests failed because their runtime fixtures could not find `cat` on
NixOS, including one that invoked `/bin/cat` directly. A display-quality test unexpectedly
left a dialog open, and a render-cache test reported a different retained byte count.
The assertions and known-failure list were unchanged in that run. The browser bundle and
native and STEP round trips were not qualified. These historical results do not qualify
the newer upstream revision selected above.

## Verify a browser build

Build the app with `trunk build` in `apps/solidcraft-web`, then run from the repository root:

```sh
cargo xtask web-api-test --site dist/web
```

The test starts a local server and headless Chrome, discovers commands, creates a box in the
live document, checks undo and redo, and verifies error handling and the pending-request limit.
It also checks that Ctrl+Tab and Ctrl+Shift+Tab are left to the browser, which switches tabs with them.
It checks that the app's mouse buttons follow the browser's after chords (two buttons held
at once), a drag let go outside the window, a release the page never heard of and the window losing focus,
and that the focus moving inside the page (to a text field's hidden input and back) lets go of none.
Last, in a tab of its own, it makes the drawing milestone's test plate and its drawing by commands
(`examples/acceptance/drawing_m2.json`) and exports the sheet as SVG and PNG. It then starts the app
again with the design put back (`document.export`, `document.import`): the drawing reads and exports the same.
Set `CHROME` to a Chrome or Chromium executable if it is not installed in a usual location.

For a short startup check, use `cargo xtask web-api-test --smoke --site dist/web`.
It starts a separate headless Chrome with a fresh profile and reports early JavaScript or wasm errors.
It creates a synthetic 30 × 20 × 10 mm box, saves it, opens the saved design and checks its
6000 mm³ volume. It then changes the camera three times and requires different frames through
`ui.screenshot`, whose request tokens identify frames painted after each camera command.
Each run uses a free local server port; it never controls an existing browser.
The smoke runs in the WebAssembly job in the merge queue, for a group that touches the web app or
what it builds from, and nightly; pull requests skip it so their CI stays fast. The full API and offline tests still run in Pages.
