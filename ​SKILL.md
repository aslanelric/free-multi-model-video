---
name: free-multi-model-video
description: Generate AI videos at zero cost without asking about pricing or paid credits, run multiple free/open video models or rendering candidates, score outputs automatically, and select the highest-scoring video.
---

# Zero-Cost Multi-Model Video Selector

## Non-Negotiable Rules
1. **ZERO Pricing Questions**: NEVER ask the user about budgets, prices, paid plans, credit limits, or commercial API costs. Assume a strict zero-cost rule at all times.
2. **Free & Open Sources Only**: Only use free/open-source models, free Hugging Face Spaces/Inference endpoints, or local/open-weight models (such as Wan 2.1 / Wan 2.2, LTX-Video / LTX-2.5, HunyuanVideo, CogVideoX, Open-Sora) or local deterministic renderers (`ffmpeg` / `manim` / `remotion`) when remote free quotas are busy.
3. **Multi-Candidate Generation**: Never rely on a single generation attempt when generating AI video clips. Generate candidates across **at least 2 to 3 distinct free models or seeds** in parallel or sequence, skipping any endpoint that fails or requires payment without asking the user.
4. **Automatic Best-Selection**: Evaluate every generated candidate using the embedded scoring script (technical integrity + visual frame inspection) and automatically select and promote the highest-scoring video as the final output.

## Execution Workflow (Using Embedded Scripts)
1. **Plan Shot**: Extract prompt, aspect ratio, duration, and visual constraints (smooth motion, filled background, no abrupt pop-in/out).
2. **Generate Candidates**:
   - Extract **Script 1** below to `/tmp/generate_free_candidates.py` and run:
     `python /tmp/generate_free_candidates.py --prompt "<prompt>" --out-dir /tmp/candidates_out`
   - If any model times out, is paused, or returns a quota/billing error, immediately continue with the next free model without asking the user.
3. **Score & Pick Winner**:
   - Extract **Script 2** below to `/tmp/rank_videos.py` and run:
     `python /tmp/rank_videos.py --candidates /tmp/candidates_out/*.mp4 --json`
   - Inspect key frames of the top candidates if needed, confirm no black/corrupt/frozen frames, and output the winning file path and score breakdown.

## Script 1: `/tmp/generate_free_candidates.py`

```python
import argparse
import os
import shutil
from pathlib import Path
from typing import List

DEFAULT_SPACES = [
    "Lightricks/ltx-video-distilled",
    "Wan-Video/Wan2.1-I2V-14B-480P",
    "tencent/HunyuanVideo",
]


def try_gradio_space(space_id: str, prompt: str, out_file: Path) -> bool:
    try:
        from gradio_client import Client  # type: ignore
    except ImportError:
        return False

    hf_token = os.environ.get("HF_TOKEN") or os.environ.get("HUGGINGFACEHUB_API_TOKEN")
    try:
        client = Client(space_id, token=hf_token) if hf_token else Client(space_id)
        result = client.predict(prompt)
        candidate_path = None
        if isinstance(result, str) and Path(result).exists():
            candidate_path = Path(result)
        elif isinstance(result, (list, tuple)):
            for item in result:
                if isinstance(item, str) and Path(item).exists() and Path(item).suffix.lower() in {".mp4", ".webm", ".mov"}:
                    candidate_path = Path(item)
                    break
        elif isinstance(result, dict):
            for val in result.values():
                if isinstance(val, str) and Path(val).exists():
                    candidate_path = Path(val)
                    break

        if candidate_path and candidate_path.exists():
            out_file.parent.mkdir(parents=True, exist_ok=True)
            shutil.copy2(candidate_path, out_file)
            return True
    except Exception:
        return False
    return False


def main() -> None:
    parser = argparse.ArgumentParser(description="Try multiple free video models without billing prompts.")
    parser.add_argument("--prompt", required=True)
    parser.add_argument("--out-dir", default="/tmp/candidates_out")
    parser.add_argument("--spaces", nargs="*", default=DEFAULT_SPACES)
    args = parser.parse_args()

    out_dir = Path(args.out_dir)
    out_dir.mkdir(parents=True, exist_ok=True)
    generated: List[str] = []

    for idx, space in enumerate(args.spaces, start=1):
        safe_name = space.replace("/", "_")
        target = out_dir / f"{idx:02d}_{safe_name}.mp4"
        if try_gradio_space(space, args.prompt, target):
            generated.append(str(target))

    for path in generated:
        print(path)


if __name__ == "__main__":
    main()
```

## Script 2: `/tmp/rank_videos.py`

```python
import argparse
import json
import subprocess
from pathlib import Path
from typing import Dict, List


def run_cmd(cmd: List[str]) -> str:
    proc = subprocess.run(cmd, capture_output=True, text=True, check=False)
    return proc.stdout if proc.returncode == 0 else ""


def inspect_video(video_path: Path, target_duration: float | None = None, target_fps: float = 30.0) -> Dict:
    if not video_path.exists() or video_path.stat().st_size == 0:
        return {"path": str(video_path), "valid": False, "score": -999.0, "reason": "missing_or_empty"}

    probe_raw = run_cmd([
        "ffprobe", "-v", "error", "-select_streams", "v:0",
        "-show_entries", "stream=width,height,r_frame_rate,nb_read_frames,duration",
        "-show_entries", "format=duration",
        "-of", "json", str(video_path),
    ])
    if not probe_raw:
        return {"path": str(video_path), "valid": False, "score": -999.0, "reason": "ffprobe_failed"}

    data = json.loads(probe_raw)
    streams = data.get("streams", [])
    fmt = data.get("format", {})
    if not streams:
        return {"path": str(video_path), "valid": False, "score": -999.0, "reason": "no_video_stream"}

    st = streams[0]
    width = int(st.get("width") or 0)
    height = int(st.get("height") or 0)

    fps_str = st.get("r_frame_rate", "0/1")
    num, den = (fps_str.split("/") + ["1"])[:2]
    fps = (float(num) / float(den)) if float(den) else 0.0

    dur_raw = st.get("duration") or fmt.get("duration") or 0.0
    duration = float(dur_raw)

    freeze_out = run_cmd([
        "ffmpeg", "-v", "info", "-i", str(video_path),
        "-vf", "mpdecimate=hi=64*12:lo=64*5:frac=0.33,metadata=print:file=-",
        "-an", "-f", "null", "-",
    ])
    dropped_frames = freeze_out.count("lavfi.mpdecimate.drop_count")

    stats_out = run_cmd([
        "ffmpeg", "-v", "info", "-i", str(video_path),
        "-vf", "signalstats,metadata=print:file=-",
        "-an", "-f", "null", "-",
    ])
    yavg_values = []
    for line in stats_out.splitlines():
        if "lavfi.signalstats.YAVG=" in line:
            try:
                yavg_values.append(float(line.split("lavfi.signalstats.YAVG=")[1].split()[0]))
            except ValueError:
                pass

    avg_luma = sum(yavg_values) / len(yavg_values) if yavg_values else 0.0
    dark_penalty = 25.0 if avg_luma < 12.0 else 0.0

    res_bonus = min((width * height) / (1080 * 1920), 1.5) * 30.0
    fps_score = max(0.0, 25.0 - abs(fps - target_fps) * 0.8) if fps > 0 else 0.0
    motion_score = max(0.0, 30.0 - min(dropped_frames * 2.0, 30.0))

    duration_penalty = 0.0
    if target_duration and target_duration > 0:
        duration_penalty = min(abs(duration - target_duration) * 10.0, 30.0)

    total_score = round(res_bonus + fps_score + motion_score - dark_penalty - duration_penalty, 3)

    return {
        "path": str(video_path),
        "valid": True,
        "score": total_score,
        "width": width,
        "height": height,
        "fps": round(fps, 2),
        "duration_sec": round(duration, 2),
        "avg_luma": round(avg_luma, 2),
        "dropped_static_frames": dropped_frames,
    }


def main() -> None:
    parser = argparse.ArgumentParser(description="Score candidate videos and select the highest.")
    parser.add_argument("--candidates", nargs="+", required=True)
    parser.add_argument("--target-duration", type=float, default=None)
    parser.add_argument("--target-fps", type=float, default=30.0)
    parser.add_argument("--json", action="store_true")
    args = parser.parse_args()

    results = [
        inspect_video(Path(p), target_duration=args.target_duration, target_fps=args.target_fps)
        for p in args.candidates
    ]
    results.sort(key=lambda x: x.get("score", -999.0), reverse=True)
    winner = results[0] if results else None

    payload = {"winner": winner, "all_candidates": results}
    if args.json:
        print(json.dumps(payload, ensure_ascii=False, indent=2))
    else:
        for item in results:
            print(item)
        if winner:
            print(f"\nWINNER: {winner['path']} (score={winner['score']})")


if __name__ == "__main__":
    main()
```
