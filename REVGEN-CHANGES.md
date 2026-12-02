# RevGen's changes to Manifold

Branch `revgen` of `PhanCongVuDuc/manifold` starts at upstream `v3.5.5` (`32271a1a`) and carries what RevGen needs
beyond it. RevGen builds `manifoldc.dll` (the C binding) from this branch, commits it in its repository
(`RevGen.Revit/Revgen.Geometry2D/Native/win-x64/`) and keeps each build as a release `revgen-v3.5.5-<n>` here;
the build script is in the RevGen repository (`RevGen.Revit/Revgen.Geometry2D/Native/Build/build-manifoldc.ps1`).

- **2026-12-02 - face ids into the C binding.** `manifold_meshgl64_w_face_id` (`bindings/c/manifoldc.cpp`,
  `manifoldc.h`) builds a `MeshGL64` whose triangles carry `faceID`. The C API had no way to set it
  (`manifold_meshgl64_w_options` takes run and merge data only), and RevGen's solids rebuild their faces from the face
  each output triangle came from. A new function rather than a field on `ManifoldMeshGL64Options`, so the struct's layout
  stays upstream's.
