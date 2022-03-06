# featureset

`fingerlib` featureset is currently not configurable, it may be in the future.

Meanwhile, it is mandatory to patch `hfinger` library to follow the same featureset and have the same results.

## Featureset specs

The feautureset implements [all available features described by `hfinger`](https://github.com/CERT-Polska/hfinger/blob/master/docs/feature_description.md), including the 6th URI feature which is **not** in the most complete embedded featureset (`-m 4`): `Number of variables in the URI, represented as an integer`.

For all numerical values with different representations possible (rounded integer or floating-point), **floating-point number to rounded one decimal place** has been chosen.

### Examples

| Request URI                                                                                           | Fingerprint                                      |
|-------------------------------------------------------------------------------------------------------|--------------------------------------------------|
| GET `/mutillidae/index.php?page=redirectandlog.php&forwardurl=http://www.evil.com HTTP/1.1`           | `1.9\|2\|1.0\|php\|1.7\|2\|1.3\|GE\|1\|\|\|\|\|` |
| GET `/www.appinf.com:88/sample/anothersubdir/just_a_test/a?example-query=a&other=value#frag HTTP/1.1` | `1.9\|5\|1.0\|\|1.4\|2\|0.5\|GE\|1\|\|\|\|\|`    |

## Patching `hfinger`

### Finding the library location

You can locate the binary location of the library through `where hfinger`. Looking into the parent directory will let you find the `lib/` folder where are located your python libraries, such as `hfinger`.

By default, libraries are located under your `HOME` directory:
- binary: `/home/<user>/.local/bin/hfinger` (you don't need to edit this one)
- library: `/home/<user>/.local/lib/python<version>/site-packages/hfinger` (2 files need to be patched)

### Patch files

**Note**: full patched files are available [here](https://gist.github.com/Xisabla/8176ab65b5cc09da6a3db7967f4f23c0).

Under the library directory, you need to add the featureset in the `configs.py` file, after line 128:

```
@@ -126,6 +126,24 @@
             (13, "f"),
         ]
     ),
+    5: OrderedDict(
+        [
+            (0, "f"),
+            (1, "s"),
+            (2, "f"),
+            (3, "s"),
+            (4, "f"),
+            (5, "i"),
+            (6, "f"),
+            (7, "s"),
+            (8, "s"),
+            (9, "s"),
+            (10, "s"),
+            (11, "s"),
+            (12, "f"),
+            (13, "f"),
+        ]
+    )
 }
 METHODS = {
     "GET",
```

You will also need to add the cli option in `analysis.py`, around line 99:

```
@@ -96,13 +96,14 @@
         "--mode",
         type=int,
         default=2,
-        choices=[0, 1, 2, 3, 4],
+        choices=[0, 1, 2, 3, 4, 5],
         help="Fingerprint report mode. "
         "\n0 - similar number of collisions and fingerprints as mode 2, but using fewer features, "
         "\n1 - representation of all designed features, but a little more collisions than modes 0, 2, and 4, "
         "\n2 - optimal (the default mode), "
         "\n3 - the lowest number of generated fingerprints, but the highest number of collisions, "
-        "\n4 - the highest fingerprint entropy, but slightly more fingerprints than modes 0-2",
+        "\n4 - the highest fingerprint entropy, but slightly more fingerprints than modes 0-2"
+        "\n5 - full data",
     )
     my_parser.add_argument(
         "-v",
```

You can now use the featureset using `hfinger -m 5`