# ⚠️ Deprecated

This package (`WebSharper.ThreeJs.TrackballControls`) is **no longer maintained**. The
three.js addon controls are now part of the main
[`WebSharper.ThreeJs`](https://github.com/dotnet-websharper/threejs) package,
which targets three.js 0.187+ and binds `TrackballControls` alongside `OrbitControls`,
`MapControls`, `TrackballControls`, `FlyControls`, `FirstPersonControls`,
`PointerLockControls`, `ArcballControls`, `DragControls` and
`TransformControls`.

This repository targeted the r67-era binding (the global `THREE` object and the
`WebSharper.ThreeJs.THREE` namespace), which no longer exists, so the package
does not compile against current `WebSharper.ThreeJs` releases. Use
`WebSharper.ThreeJs` instead:

```bash
dotnet add package WebSharper.ThreeJs
```

The repository is archived and kept for historical reference.
# TrackballControls

WebSharper binding for TrackballControls, which enables controlling a three.js camera with mouse or touchscreen.

## Example
```fsharp
let camera = new THREE.PerspectiveCamera(45., 16./9.)

let controls = new THREE.TrackballControls(camera)

//---
//Render loop
[<Inline "requestAnimationFrame($0)">]
let render (frame : unit -> unit) = X<unit>

let rec frame () =
	renderer.render(scene, camera)
	controls.Update()

	render frame
//---
```