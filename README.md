# morphometrics

Code accompanying the paper:

> Westfechtel SD, von der Stück MS, Barajas Ordonez FM, et al. **External validation and large-scale application of AI-based multi-parametric lower-limb morphometry from torsional MRI.** *European Radiology* (2026). https://doi.org/10.1007/s00330-026-13223-x

The `morphometry` Python package computes orthopaedic parameters of the hip, knee, ankle and whole leg from segmentation masks of MRI and CT images.

> **This repository is a snapshot.** It is a stripped-down version of [swestfechtel/morphometry](https://github.com/swestfechtel/morphometry) and preserves the state of the code used for the paper. Development continues in that repository, which has since changed substantially, so its results may differ from those produced here. Use this repository to follow or reproduce the paper, and the other one for new work.

## Measurements

| Region | Module | Measurements |
|---|---|---|
| Hip | `morphometry/hip.py` | CCD angle, anteversion, alpha angle, center-edge angle, acetabular anteversion and depth, femoral offset, femoral head to acetabulum distance, cartilage thickness |
| Femur | `morphometry/femur.py` | Femoral torsion (MRI: `lee`, `murphy` or `tomczak` method; separate CT version) |
| Knee | `morphometry/knee.py` | Knee rotation angle, joint line convergence angle |
| Knee cartilage | `morphometry/cartilage/knee.py` | Femoral and tibial cartilage thickness per subregion |
| Tibia | `morphometry/tibia.py` | Tibial torsion |
| Ankle | `morphometry/ankle.py` | Plafond-malleolus angle (incomplete: the plafond reference line is a placeholder) |
| Whole leg | `morphometry/whole_leg.py` | Mechanical axis deviation, hip-knee-ankle angle, bone length |

Functions ending in `_ct` are intended for whole-leg CT segmentations.

### Measurements used in the paper

The paper covers the following parameters, all measured on torsional MRI. The other measurements in this repository, including everything for CT and cartilage, are not part of it.

| Parameter | Function |
|---|---|
| Femoral torsion (Murphy's method) | `femur.calculate_femoral_torsion(..., method="murphy")` |
| Tibial torsion (Ulm/Waidelich method) | `tibia.calculate_tibial_torsion` |
| CCD angle | `hip.calculate_ccd` |
| Knee rotation angle | `knee.calculate_knee_rotation_angle` |
| Femoral and tibial length | `whole_leg.calculate_bone_length` (`tibia=True` for the tibia) |

Leg length is the sum of femoral and tibial length, and leg length discrepancy is the absolute difference between the two legs. The scripts for the cohort processing and statistical analysis are not included.

## Installation

Requires Python 3.10 or newer. The package is not pip-installable, so run your code from the repository root or add the root to `PYTHONPATH`.

```bash
git clone https://github.com/TruhnLab/morphometrics.git
cd morphometrics
pip install -r morphometry/requirements.txt
```

The `requirements.txt` in the repository root is a freeze of a full development environment (including PyTorch and nnU-Net) and is not needed to run the measurements.

## Segmentation model

This repository does not contain the segmentation model. The model for hip, knee and ankle MRI is available as a Docker image on Docker Hub: **[swestfechtel/nnunet_torsion](https://hub.docker.com/r/swestfechtel/nnunet_torsion)**. It contains the trained weights of an nnU-Net (ResEnc XL, 3D full resolution, 5-fold ensemble) for each region.

It requires an NVIDIA GPU and the NVIDIA Container Toolkit. The download is about 20 GB.

The container expects one input folder per region, and all three must contain an image. File names must end in `_0000.nii.gz`, which nnU-Net removes in the output.

```bash
mkdir -p data/{hip,knee,ankle}/{input,output}
cp /path/to/hip.nii.gz   data/hip/input/hip_0000.nii.gz
cp /path/to/knee.nii.gz  data/knee/input/knee_0000.nii.gz
cp /path/to/ankle.nii.gz data/ankle/input/ankle_0000.nii.gz

docker pull swestfechtel/nnunet_torsion:1.2.0
docker run --rm --gpus all --shm-size 32G \
    -v "$PWD/data:/app/mnt" swestfechtel/nnunet_torsion:1.2.0
```

The masks are written to `data/<region>/output/<region>.nii.gz` with these labels:

| Region | Labels |
|---|---|
| Hip | 1 = femur |
| Knee | 1 = femur, 2 = tibia |
| Ankle | 1 = tibia, 2 = fibula |

The model does not segment the acetabulum, cartilage or whole-leg CT. Measurements that need those require masks from another source.

## Usage

### Python

This example computes femoral and tibial torsion for one leg from the masks produced above:

```python
import nibabel as nib

from morphometry.femur import calculate_femoral_torsion
from morphometry.image_io import Segmentation
from morphometry.tibia import calculate_tibial_torsion


def load(path):
    mask = Segmentation.from_nibabel(nib.load(path))
    mask.transform_coordinate_system()  # required: measurements assume LPI orientation
    mask.remove_outliers()
    return mask


def image_left(mask):
    """Return the left half of the image, which shows the patient's right leg."""
    half = mask.array[: mask.shape[0] // 2]
    return Segmentation.from_nibabel(nib.Nifti1Image(half, mask.affine))


hip, knee, ankle = (load(f"data/{r}/output/{r}.nii.gz") for r in ("hip", "knee", "ankle"))

# Slice thickness correction, as used in docker/compute_torsion.py
x_ratio = abs(hip.spacing[2]) / 2 * abs(hip.spacing[0])

femoral = calculate_femoral_torsion(
    image_left(hip), image_left(knee).array, side="left", method="murphy", x_ratio=x_ratio
)
tibial = calculate_tibial_torsion(
    image_left(knee).array, image_left(ankle).array,
    tibia_label_knee=2, tibia_label_ankle=1, fibula_label=2, side="left",
)
print(f"Femoral torsion: {femoral:.1f}°, tibial torsion: {tibial:.1f}°")
```

Points to note:

- **`side` is the image side, not the patient side.** In the required orientation, the left half of the image is the patient's right leg.
- **Most functions expect a single leg**, so split bilateral images first. Acetabular anteversion and the center-edge angle are exceptions: they take the whole hip image.
- **Label values differ between images.** Pass them explicitly if your masks use other labels than the function defaults.
- **Failed measurements raise exceptions.** Catch `RuntimeError`, `ValueError` and `AssertionError` when processing many cases.

### Docker

`morphometry/Dockerfile` packages the torsion measurements, which compute femoral torsion (Lee and Murphy) and tibial torsion for both legs. Build it locally to use the code in this repository. The published `swestfechtel/torsion` image is built from the newer development repository.

```bash
docker build -t morphometrics-torsion morphometry/

mkdir -p torsion
for r in hip knee ankle; do
    cp "data/$r/output/$r.nii.gz" "torsion/${r}_segmentation.nii.gz"
done

docker run --rm --user "$(id -u):$(id -g)" -v "$PWD/torsion:/app/temp" morphometrics-torsion
```

The container writes three files to the mounted folder. `left` and `right` refer to the patient side here.

- `results.json`: torsion angles in degrees, `NaN` where a measurement failed
- `landmarks.json`: voxel coordinates of the reference lines, in the LPI-oriented image
- `errors.json`: tracebacks of failed measurements

## Citation

If you use this code or the segmentation model, please cite:

```bibtex
@article{westfechtel2026morphometry,
  title   = {External validation and large-scale application of {AI}-based multi-parametric lower-limb morphometry from torsional {MRI}},
  author  = {Westfechtel, Simon D. and von der St{\"u}ck, Marc S. and Barajas Ordonez, Felix M. and Lemessa, Jonathan and Eschweiler, Dennis and Fischer, Wolfgang and de Castilhos, Juliana and Kuhl, Christiane K. and Truhn, Daniel and Nebelung, Sven},
  journal = {European Radiology},
  year    = {2026},
  doi     = {10.1007/s00330-026-13223-x}
}
```

## License

[GNU General Public License v3.0](LICENSE)
