Myre can display fonts in 3D. This requires processing fonts into a useful form for rendering as part of the content pipeline. There are several ways to render fonts:

## Static String

A string which is known at build time. Use the "Myre Static String Processor" to build a ModelMesh which can be imported and renderered as a normal mesh.

## Vertex Font

For strings which are only known at runtime. Use the "Myre Vertex Font Processor" to build a vertex font which can be converted into a mesh at runtime.