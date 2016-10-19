
```bash
pip install gmpy
conda install scipy cython numpy pandas matplotlib bokeh pillow jupyter notebook
```

Topo commit: 15779b7616d3bee64acc2f8eeb21c63d71f8e2e5 [HEAD^]

HoloViews commit: 89364920a2d533b0c6c9eb350e71b9e23600ecd5

Param commit: 1c4457bb914b7ab35612b62e6dbfe2e4d10464b5

Featuremapper: 716be1e96d917f8e867dff16604cfced3ebf6b24 [up-to-date]

Lancet: a0d20be9ac17e9fb9a7a1c0555305b652689e8e9  [up-to-date]

Submodules:

```diff
modified   external/featuremapper
@@ -1 +1 @@
-Subproject commit b2ddf28194bc91107f4562938e785c01c7d1a2cd
+Subproject commit 716be1e96d917f8e867dff16604cfced3ebf6b24
modified   external/holoviews
@@ -1 +1 @@
-Subproject commit 2f2aadedd634e9cb9af7e43b379089e80a5bdc53
+Subproject commit 89364920a2d533b0c6c9eb350e71b9e23600ecd5
modified   external/imagen
@@ -1 +1 @@
-Subproject commit d451081ad903f81e89959403c755f20ebff4f2f8
+Subproject commit 0de9c63b292cdd5e98adf817f7e66f16a70524d8
modified   external/lancet
@@ -1 +1 @@
-Subproject commit 25b703968ba368a7cfc047503f1891f453cafc5e
+Subproject commit a0d20be9ac17e9fb9a7a1c0555305b652689e8e9-dirty
modified   external/param
@@ -1 +1 @@
-Subproject commit a35c2a3ac237171be22302068cd4ed88319ef716
```

```diff
--- a/.gitignore
+++ b/.gitignore
@@ -31,4 +31,6 @@ doc/Reference_Manual/*.rst
 /doc/test_data
 /*.ipynb
 topo/optimized/optimized.c
-notebooks/
\ No newline at end of file
+notebooks/
+models/TCAL/
```