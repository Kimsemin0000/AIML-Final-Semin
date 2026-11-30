2026-2 인공지능과 머신러닝 기말 프로젝트 (20215289 김세민)

## Assignment 3 - 3D Motion Data Post-Processing

런지 영상에서 추출한 3D 키포인트에 높이 보정(제공 코드)과 이동평균 스무딩(추가)을 적용

### 파일
- `p1_2_post_processing.py` : 후처리 코드 (`smooth_motion` 추가, K = 5)
- `Lunge.npz` : 런지 영상 70프레임에서 추출한 raw 키포인트
- `Lunge_target.csv` : 높이 보정 결과 (Unity용)
- `Lunge_smooth.csv` : 스무딩 + 높이 보정 결과 (Unity용)

### 실행
1. `p1_2_post_processing.py` → `final_project/scripts/` 에 넣기
2. `Lunge.npz` → `final_project/data/raw_keypoints/` 에 넣기
3. `final_project` 폴더에서 실행

```
python scripts/p1_2_post_processing.py
```

4. `data/processed/` 에 `_raw.npy`, `_target.npy / .csv`, `_smooth.npy / .csv` 생성
