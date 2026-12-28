# Electronics Component Detection

A YOLOv5s model that finds electronic components in photos, with a training pipeline, a small Flask app and a Dockerfile.

> **Known issue: component names are not reliable yet.** The class names in `data.yaml` were matched to label IDs alphabetically, so some boxes show the wrong name. For example, a water sensor is labeled `TactSwitch`. The boxes and class IDs come from the dataset, but the names must be corrected before the app is used.

## Results

From the [training notebook](research/Components_Detection_Fullpipeline_YoloV5.ipynb), on 438 validation images with 2,600 labeled components:

| Metric | Value |
|---|---|
| Precision | 0.842 |
| Recall | 0.889 |
| mAP@0.5 | 0.891 |
| mAP@0.5:0.95 | 0.570 |

![Training and validation curves over 50 epochs](assets/training_results.png)

These scores compare class IDs, so the naming issue should not change them. They are validation results. No separate test result is recorded, and only 45 of the 61 classes appear in the validation set.

## Training setup

| Setting | Value |
|---|---|
| Model | YOLOv5s, pretrained weights |
| Classes | 61 |
| Image size | 416 x 416 |
| Batch size | 16 |
| Epochs | 50 in the notebook, 3 by default in the pipeline |

To reproduce the notebook result, set `MODEL_TRAINER_NO_EPOCHS` to 50 in `componentsDetection/constant/training_pipeline/__init__.py`.

## Pipeline

1. **Data ingestion:** downloads and extracts the dataset.
2. **Data validation:** checks that the expected files are present.
3. **Training:** fine-tunes YOLOv5s and saves `yolov5/best.pt`.

## Run it

```bash
git clone https://github.com/harithsya24/Components_Identification_system.git
cd Components_Identification_system
pip install -r requirements.txt
mkdir -p data
python app.py
```

Open `http://localhost:8080`. The dataset and trained weights are not in the repository, so train first by opening `/train` or put your own weights at `yolov5/best.pt`.

With Docker:

```bash
docker build -t components-detection .
docker run -p 8080:8080 components-detection
```

## Repository layout

| Path | Contents |
|---|---|
| `componentsDetection/` | Ingestion, validation and training code |
| `research/` | Training and annotation notebooks |
| `templates/` | Web page for the Flask app |
| `yolov5/` | Copy of Ultralytics YOLOv5 |
| `.github/workflows/` | Builds and publishes the Docker image. The lint and test steps are placeholders. |

## Next steps

1. Replace the class names with the dataset's original list.
2. Evaluate on a separate test set.
3. Add automated tests.

## License

- Project code: [MIT](LICENSE)
- `yolov5/`: [AGPL-3.0](yolov5/LICENSE), by Ultralytics. Its terms also apply when you use or share this project with YOLOv5.
- Dataset: ElectroCom61, CC BY 4.0
