# AI End-to-End Radiation Treatment Planning Under One Second

## 🏥 Overview

AIRT is an end-to-end deep-learning framework that generates single-arc VMAT prostate
plans from CT images and structure contours, including leaf sequencing.

The peer-review package provides an inference-only Docker image and a smoke-test case.
The smoke test verifies pipeline execution; it does not reproduce the manuscript's
quantitative results. Reproducing those results requires the study's full evaluation
protocol, including the REQUITE cohort, dose calculation in Eclipse, and DVH analysis.
The study's derived REQUITE RTSTRUCTs and RTPLAN templates are not included because
their redistribution requires authorization.

## To finetune

The peer-review Docker package is inference-only and does not provide training code.

## To evaluate

Clone this repository with Git LFS installed, then fetch the image parts and
reassemble the archive in Windows PowerShell:

```powershell
git lfs pull
$parts = @(Get-ChildItem .\container_parts\dl_rtp_image_1.0.0_20260501.tar.gz.part* | Sort-Object Name)
if ($parts.Count -ne 4 -or ($parts | Where-Object { $_.Length -lt 1000000 }).Count -gt 0) {
  throw "Image parts are missing; install Git LFS and run git lfs pull."
}
$archivePath = ".\dl_rtp_image_1.0.0_20260501.tar.gz"
$archiveStream = [System.IO.File]::Create($archivePath)
try {
  foreach ($part in $parts) {
    $sourceStream = [System.IO.File]::OpenRead($part.FullName)
    try { $sourceStream.CopyTo($archiveStream) } finally { $sourceStream.Dispose() }
  }
} finally {
  $archiveStream.Dispose()
}
docker load -i $archivePath
New-Item -ItemType Directory -Force -Path .\smoke_test\output | Out-Null
docker run `
  --gpus all `
  -v "${PWD}\smoke_test\input:/data/input:ro" `
  -v "${PWD}\smoke_test\output:/app/end2end_training/lightning_logs/e2e" `
  -it `
  --name dl_rtp_container `
  dl_rtp_image:1.0.0_20260501 bash
```

Inside the container, run the smoke test using the RTPLAN template:

```bash
python -m end2end_training.inference_main \
  --config end2end_training/config/docker_config.yaml \
  --single_ct_path /data/input/CT/ \
  --single_rtstruct_path /data/input/RS.dcm \
  --single_rtplan_template /data/input/RP.dcm
```

The outputs are `RTPLAN_e2e.dcm`, `leaf_pos.json`, and `leaf_mu.json` in
`smoke_test/output/SINGLE_CASE/`. See the Docker guide included with the peer-review
package for other input modes, batch processing, and platform-specific instructions.

### Prerequisites

- Docker with NVIDIA GPU support and a compatible NVIDIA driver.
- Git LFS to download the container image parts.
- This repository's container image and smoke-test data.

### Getting Help

- Please email simon.arberet@siemens-healthineers.com.

## License

This software is licensed under the GNU GENERAL PUBLIC LICENSE, Version 3, 29 June 2007. See [LICENSE](LICENSE).

## Acknowledgments

The smoke-test prostate phantom dataset was obtained from
[SlicerRT/SlicerRtData](https://github.com/SlicerRt/SlicerRtData/tree/master/eclipse-8.1.20-phantom-prostate)
and is distributed under the 3D Slicer License (BSD-style), as-is and without warranty.
The CT was used as-is; the RTSTRUCT and RTPLAN were modified for the smoke test.
