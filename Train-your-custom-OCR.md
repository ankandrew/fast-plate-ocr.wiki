## Data Labeling

All cropped plates images need to be placed the training and validation folder accordingly. The structure is the following

```
├───train_val_set
│   │   train_anotaciones.txt
│   │   valid_anotaciones.txt
│   │
│   ├───train
│   │       train_img_1.png
│   │       train_img_2.png
|   |
│   └───valid
│           val_img_1.png
|           val_img_2.png

```

*Here we just have two images for the training/vat set.*

Once all images have been placed in their respective folder, we need to reference these plates by *filename* and specify their *ground truth plate text*. The .txt structure for train/val is the following:

### Train

```
train_val_set/train/train_img_1.png	ABC123CD
train_val_set/train/train_img_2.png	A107KPU
```

### Val

```
train_val_set/valid/val_img_1.png	ABC123
train_val_set/valid/val_img_2.png	GFH349
```

***Note**: path is relative to the root (cnn-ocr) folder and values are separated by '\t' (TAB)*

You can use [this](https://github.com/ankandrew/Plate_Labeler/releases/tag/v2.0) C++ Qt basic GUI to label the plates. This structure will be automatically generated.

## Training

Once finished the labeling, everything is ready to train the model. You can adjust the following settings:

```
usage: train.py [-h] [--show-aug] [--modelo-cpu] [--dense]
                [--annotations ANOTACIONES_PATH]
                [--val-annotations VAL_ANOTACIONES_PATH] [--height HEIGHT]
                [--width WIDTH] [--lr LR] [--batch-size BATCH_SIZE]
                [--output-dir OUTPUT_PATH] [--epochs EPOCHS] [--cut-out]
                [--blur] [--graficos]

optional arguments:
  -h, --help            show this help message and exit
  --show-aug            Don't train, just visualize the DataAug settings
  --modelo-cpu          CPU Model, replaces normal Conv. with DepthWise
  --dense               Include dense layers, or directly feed features
                        volume to the softmax layers (better w/o)
  --annotations ANNOTATIONS_PATH
                        Path to the training .txt previously generated
  --val-annotations VAL_ANNOTATIONS_PATH
                        Path to the val.txt previously generated
  --height HEIGHT       Height to which training images will be resized
  --width WIDTH         Width to which training images will be resized
  --lr LR               Initial learning rate, default: 0.001
  --batch-size BATCH_SIZE
                        Batch-size, the bigger the faster will train
                        Depends on your memory available
  --output-dir OUTPUT_PATH
                        (Optional) Folder path to which the model will be
                        saved. If not specified, a new folder will be created
                        in cnn-ocr folder
  --epochs EPOCHS       Number of epochs to which model will be trained. Note
                        that this will finish before if Early Stopping doesn't
                        see any improvement, (settings specified in train.py)
  --cut-out             Apply black rectangles to plates for more robust learning
  --blur                Apply Motion blur to simulate plate out-of-focus/in-movement
  --graficos            Save statistics and graph of the different metrics, including LR
```

### Example

To train for 600 epochs with CutOut and MotionBlur, without dense layer, with `H=70`, `W=140` and showing stats/graphs:

`python train.py --anotations results.txt --val-annotations results_val.txt --height 70 --width 140 --batch-size 128 --epochs 600 --cut-out --blur --graficos`