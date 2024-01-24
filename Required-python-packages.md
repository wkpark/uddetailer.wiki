All required packages are automatically installed. However, in some cases, the correct package version may not be installed, causing problems when running.

- `mmcv == 2.1.0`
- `mmengine == 0.8.5`
- `mmyolo == 0.6.0`

----
- mmyolo 0.6.0 may not work with `mmcv` == `2.1.1` but you can fix this issue by patching manually. fix version restriction at `venv/Lib/site-packages/mmyolo/__init__.py` (fix  `mmcv_maximum_version = '2.1.0'` to `mmcv_maximum_version = '2.1.1'` works just fine.

- mmengine `0.9.1` will not work under windows. but you can use mmengine `0.9.1` + patched `bitsnbytes` at https://github.com/wkpark/bitsandbytes/actions/runs/6887358987 (login github and scroll down you will find a downloadable artifacts)

## Notes
Even if you can't use `mmdet` models due to issues like `mmcv` version issue, you can still use `mediapipe_*` models or `ultralytics` yolov8 models.


