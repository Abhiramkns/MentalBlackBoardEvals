# Example to run Prediction Task
```
python eval_prediction.py \
    --model-name Qwen/Qwen2.5-VL-7B-Instruct \
    --task Prediction \
    --json-path <path to data> \ 
    --img-text-root <path to images>
```

# Example to run Prediction 2D Task
```
python eval.py \
    --model-name Qwen/Qwen2.5-VL-7B-Instruct \
    --task Prediction_2D_images \
    --json-path <path to data> \ 
    --img-text-root <path to images>
```
# Example to run Prediction Video Task
```
python eval_prediction_video.py \
    --model-name Qwen/Qwen2.5-VL-7B-Instruct \
    --json-path <path to data> \ 
    --img-text-root <path to images>
```

# Example to run Planning Task
```
python eval_planning_2D.py \
    --model-name Qwen/Qwen2.5-VL-7B-Instruct \
    --task Planning_2D_images \
    --json-path <path to data> \ 
    --img-text-root <path to images>
```

# Example to run Generalization Task
```
python eval_generalization_2D.py \
    --model-name llava-hf/llava-onevision-qwen2-7b-si-hf \
    --task Generalization_2D_images \
    --json-path <path to data> \ 
    --img-text-root <path to images>
```