### EX-4D
生成 Recamera 结果：
使用 `generate.py` 进行生成，若要修改输出FPS可到 generate.py 中修改参数。
```bash
python generate.py --color_video outputs/2/color_180.mp4 --mask_video outputs/2/mask_180.mp4 \
 --output_video outputs/2/output.mp4 --height 720 --width 1280
```

模型路径：
```
EX-4D/
├── models/
│   ├── EX-4D/
│   └── Wan-AI/
│       └── Wan2.1-I2V-14B-480P/          
```