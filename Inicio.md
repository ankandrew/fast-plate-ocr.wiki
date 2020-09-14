## Entrenar

Si no quieren utilizar los modelos entrenados que se encuentran en `models/`, pueden **entrenar de cero**. (O modificar el codigo para freezar los primeros layers y hacer **fine-tuning**).

#### Formato para el entrenamiento

Para las imagenes y anotaciones se tiene que:
1. Mover las imagenes (sin procesar) de las patentes en `train_val_set/train/`
2. En el archivo `train_val_set/train_anotaciones.txt` escribir las anotaciones en formato (**separado por tab**)
```
train_val_set/train/patente_img.png	ABC123DE
```

***Recomendado**: hacer lo mismo que lo de arriba para el set de validacion* 
1. Igual que el anterior pero copiar las imagenes en `train_val_set/valid/`
2. Parecido al anterior pero ahora en el archivo `train_val_set/valid_anotaciones.txt`, con formato (**separado por tab**)
```
train_val_set/valid/patente_img.png	123ABC
```

*No hay que convertir a blanco & negro las imagenes ni ajustar el tamaño. Tampoco hay que rellenar con '_' las patentes de 6 digitos, **se hace todo automatico***

#### Herramienta para labelear

Pueden usar esta [app](https://github.com/ankandrew/Plate_Labeler) hecha en C++ con Qt para anotar su propio dataset de patentes. 

### Opciones

```
usage: train.py [-h] [-vis] [-cpu] [-i ANOTACIONES_PATH]
                [-v VAL_ANOTACIONES_PATH] [-alt HEIGHT] [-anc WIDTH] [-lr LR]
                [-b BATCH_SIZE] [-o OUTPUT_PATH] [-e EPOCHS] [-ca] [-ba] [-g]

optional arguments:
  -h, --help            show this help message and exit
  -vis, --visualizar-aug
                        Visualizar Data Augmentation (no entrenar)
  -cpu, --modelo-cpu    Alternativamente elegir entrenar el modelo para CPU
  -i ANOTACIONES_PATH, --anotaciones ANOTACIONES_PATH
                        Path del .txt que contiene las anotaciones
  -v VAL_ANOTACIONES_PATH, --val-anotaciones VAL_ANOTACIONES_PATH
                        Path del .txt que contiene las anotaciones
  -alt HEIGHT, --altura HEIGHT
                        Alto de imagen a utilizar
  -anc WIDTH, --ancho WIDTH
                        Ancho de imagen a utilizar
  -lr LR, --learning-rate LR
                        Valor del learning rate
  -b BATCH_SIZE, --batch-size BATCH_SIZE
                        Tama±o del batch, predeterminado 1
  -o OUTPUT_PATH, --output-dir OUTPUT_PATH
                        Path para guarda el modelo
  -e EPOCHS, --epochs EPOCHS
                        Cantidad de Epochs(cuantas veces se ve el dataset
                        completo
  -ca, --cut-out        Aplicar cut out a las imagenes, adicionalmente al
                        Augmentation normal
  -ba, --blur           Aplicar blur a las imagenes, adicionalmente al
                        Augmentation normal
  -g, --graficos        Guardar imagenes graficos de entrenamiento (loss,
                        cat_acc, etc...)
```

#### Ejemplo 1

Para entrenar con 
* Por 500 epochs (aunque hay por default [EarlyStopping](https://www.tensorflow.org/api_docs/python/tf/keras/callbacks/EarlyStopping))
* Learning rate inicial de 0.001 con [Adam](https://www.tensorflow.org/api_docs/python/tf/keras/optimizers/Adam)
* Mini-batch de 64 (Disminuirlo si la GPU se queda sin memoria)
* Alto y Ancho de 70 x 140 (experimenten con otros)
* Graficos de entrenamiento (loss y de las 3 metricas personalizada)
* CutOut

```posh
python train.py --epochs 500 --learning-rate 0.001 --batch-size 64 --altura 70 --ancho 140 --graficos --cut-out
```

#### Ejemplo 2

Para entrenar con 
* Mini-batch de 32
* Alto y Ancho de 50 x 120
* Graficos de entrenamiento
* Motion Blur
* Para CPU

```posh
python train.py --modelo-cpu --batch-size 32 --altura 50 --ancho 120 --graficos --blur
```

Los graficos/estadisticas se guardan en la carpeta principal, y el modelo tambien con el nombre `model2m_trained.h5`. Para cambiar el lugar de destino del modelo a guarda usar `--output-dir`

## Visualizar Data Augmentation

**Recomendado**: Antes de entrenar es recomendado que se visualice el tipo de Augmentation que va a recibir el modelo. Para esto se ejecuta:

```posh
python train.py --visualizar-aug
```

![Ejemplo de salida](https://i.imgur.com/ZAGHz45.png)

De esta forma se puede ajustar/mejorar la augmentation que se encuentra en `train.py`