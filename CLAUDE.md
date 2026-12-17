# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

`morphometry` is a Python package (3.10+, uses `X | Y` type unions) that computes lower-limb morphometric parameters (femoral/tibial torsion, CCD, alpha and center-edge angles, acetabular anteversion, mechanical axis, cartilage thickness, ...) from **segmentation masks** of MRI and CT images. It does not perform segmentation itself; the hip/knee/ankle MRI model is the Docker image [`swestfechtel/nnunet_torsion`](https://hub.docker.com/r/swestfechtel/nnunet_torsion) (usage in `README.md`).

**This is a frozen snapshot for a research paper** (European Radiology 2026, doi:10.1007/s00330-026-13223-x; its code availability statement points here), stripped down from the actively developed `swestfechtel/morphometry` (usually checked out at `../morphometry`), which is far ahead. The code should keep matching what the paper used: do not port changes from there, refactor, or fix anything that alters measured values unless explicitly asked. Report such problems instead. The paper uses only MRI measurements: femoral torsion (`murphy`), tibial torsion, CCD, knee rotation angle and bone lengths; see the table in `README.md`.

## Commands

There is no packaging metadata, linter config or test suite. Modules use absolute imports (`from morphometry.x import ...`), so run everything from the repo root (or put it on `PYTHONPATH`).

```bash
pip install -r morphometry/requirements.txt   # minimal dependencies of the package itself
python -c "import morphometry.femur"          # import smoke test

# Torsion container; the build context must be morphometry/, not the repo root
docker build -t morphometrics-torsion morphometry/
```

- The root `requirements.txt` is a full environment freeze (torch, nnU-Net, ...) with different pins, e.g. numpy 1.26 versus `>=2.0.0` in `morphometry/requirements.txt`. The Dockerfile uses neither: it installs its own unpinned list.
- `docker/test.py` is a manual script, not an automated test. It needs the `docker` Python package (in neither the package requirements nor the Dockerfile) and has hardcoded input paths in the author's home directory. It runs `swestfechtel/torsion:latest`, which does not contain this repo's code (see next point).
- The `swestfechtel/torsion` and `swestfechtel/nnunet_torsion` images are built and released from the parent repo and used downstream. Never build or push under those names from here; use a local tag as above.
- `__pycache__/*.pyc` files are tracked despite `.gitignore`, so running code can dirty the working tree. Keep them out of commits.

## Architecture

Layers, bottom up:

- `image_io.py`: `Image` wraps a nibabel or SimpleITK image; `Segmentation` adds `remove_outliers`. `split_ct_image` crops a whole-leg CT into hip/knee/ankle. Only the nibabel backend is fully supported (`transform_coordinate_system` and `remove_outliers` raise `NotImplementedError` for sitk, and sitk arrays have a different axis order).
- `utils.py`, `bresenham.py`: geometry primitives (sphere/circle fits, contours, mask rotation, notch finding).
- `hip.py`, `knee.py`, `tibia.py`, `femur.py`, `ankle.py`, `whole_leg.py`: landmark finders (`get_*`) and the public measurements built on them (`calculate_*`). `femur.py` combines hip and knee landmarks; `tibia.py` combines knee and ankle.
- `cartilage/knee.py`: class-based `Tibia` and `Femur` cartilage subregion thickness (`mesh` ray tracing or `knn`). `Femur.calculate_thickness` needs a `Tibia` whose own `calculate_thickness` has already run, since the weight-bearing zone is derived from its landmarks.
- `docker/compute_torsion.py`: container entry point. Reads `{hip,knee,ankle}_segmentation.nii.gz` from `/app/temp` and writes `results.json`, `landmarks.json` and `errors.json` there. Failed measurements become NaN with `[0, 0, 0]` landmarks while the container still exits 0, so check `errors.json`.

The Dockerfile copies modules one by one and omits `whole_leg.py` and `cartilage/`. A new module that the torsion code imports must be added there.

## Conventions that are easy to get wrong

**Axes.** Algorithms assume arrays in `('L', 'P', 'I')` orientation: axis 0 runs towards patient left, axis 1 posterior, axis 2 inferior (so the most proximal slice has the *smallest* index). Call `transform_coordinate_system()` after loading; the functions do not check this. `ankle.py` is an exception: its malleoli code treats axis 0 as the axial axis.

**`side` means image side, not patient side.** Image left (`array[:shape[0] // 2]`) is the patient's right. `compute_torsion.py` therefore stores results computed with `side='left'` under `*_right`. In `cartilage/knee.py`, however, region names (`clt`, `crt`, `left_cwbz`, ...) refer to the patient side.

**Left/right splitting.** Most measurements take a single leg, so callers split the array in half along axis 0 and keep the original affine. Landmarks of the right half must have the left half's width added to index 0 to map back to the full image. The bilateral acetabular anteversion and center-edge functions take the unsplit hip and split internally.

**MRI versus CT variants.** The unsuffixed functions mostly work in voxel index space; `x_ratio` (slice-thickness correction) and `isotropic` compensate for anisotropic voxels. Most `*_ct` functions instead fit in physical (world) coordinates and take a `Segmentation`, not an array. World axes are flipped relative to the index axes, so left/right and superior/inferior comparisons are reversed in those functions. `get_femoral_head_center_ct` returns world coordinates, `get_femoral_head_center` voxel indices.

**Crops keep the uncropped affine.** For nibabel images `split_ct_image` slices along axis 2 without shifting the affine origin, so crop indices do not map to correct world coordinates unless the crop's start slice is added.

**Labels differ per input.** Torsion container: femur = 1 in hip and knee; tibia = 2 in knee but 1 in ankle; fibula = 2 in ankle. Whole-leg CT defaults: femur 1, tibia 2, fibula 3, patella 5, hip 7. Hip defaults: femur 1, cartilage 2, acetabulum 3. Pass labels explicitly.

**Femoral torsion methods** (`method=`): `lee`, `murphy`, `tomczak`; they differ in how the distal end of the proximal reference line is found. Landmark finders signal implausible anatomy with `RuntimeError`, `ValueError` or `AssertionError`, which batch callers are expected to catch.

**Return types vary with flags.** `plot` and `return_landmarks` change the returned tuple's shape, and in some functions `plot` accepts a matplotlib axes or PyVista plotter to draw into.
