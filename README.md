#!/usr/bin/env python3
# File: ai_video_blueprint.py
# Build an AI video prompt blueprint (JSON + shotlist CSV + captions SRT) for Veo/Gemini/Runway-like tools.
# Pure Python, no external dependencies.

import argparse, json, os, random, re, csv
from datetime import datetime
from typing import List, Dict, Any, Tuple

# ------------------------- Helpers -------------------------

CAMERA_MOVES = [
    "dolly-in", "dolly-out", "slow push-in", "push-out", "orbit-left", "orbit-right",
    "handheld micro-shake", "static locked-off", "crane-up", "crane-down",
    "parallax slide-right", "parallax slide-left", "rack-focus", "whip-pan", "top-down"
]

FRAMING = ["macro detail", "close-up", "medium", "wide", "establishing wide"]
LIGHTING = ["soft golden hour", "hard backlight", "neon rimlight", "studio softbox", "overcast soft", "moody low-key"]
TRANSITIONS = ["match cut", "crossfade", "speed ramp", "whip-pan", "hard cut", "light leak"]
MUSIC_MOODS = ["uplifting cinematic", "ambient dreamy", "energetic electronic", "modern hip-hop", "percussive rhythmic"]
TEXT_ANIM = ["fade-in", "slide-up", "kinetic scale-in", "typewriter", "glow-pop"]

def parse_aspect(s: str) -> Tuple[int,int]:
    m = re.match(r"^\s*(\d+)\s*:\s*(\d+)\s*$", s or "")
    if not m:
        return (9,16)
    return (int(m.group(1)), int(m.group(2)))

def split_durations(total: float, n: int) -> List[float]:
    """Split total seconds across n scenes with slight variation but exact sum."""
    base = total / n
    # jitter but keep min 1.0s per scene
    parts = [max(1.0, base + random.uniform(-0.35*base, 0.35*base)) for _ in range(n)]
    scale = total / sum(parts)
    parts = [max(0.8, round(p*scale, 2)) for p in parts]  # clamp min 0.8s
    # fix rounding to exact total
    diff = round(total - sum(parts), 2)
    if parts:
        parts[0] = round(parts[0] + diff, 2)
    return parts

def color_list(s: str) -> List[str]:
    if not s: return []
    return [c.strip() for c in s.split(",") if c.strip()]

def pick(lst: List[str]) -> str:
    return random.choice(lst)

def ensure_dir(path: str):
    os.makedirs(path, exist_ok=True)

def now_iso() -> str:
    return datetime.utcnow().replace(microsecond=0).isoformat() + "Z"

# ------------------------- Core Builder -------------------------

def build_blueprint(args) -> Dict[str, Any]:
    total = float(args.duration)
    n = int(args.scenes)
    aspect_w, aspect_h = parse_aspect(args.aspect)
    durations = split_durations(total, n)

    title = args.title or "Untitled Project"
    goal = args.goal or "Product teaser"
    environment = args.environment or "studio"
    vibe = [v.strip() for v in (args.vibe or "cinematic").split(",") if v.strip()]
    product_points = [p.strip() for p in (args.product or "").split(";") if p.strip()]
    brand_cols = color_list(args.brand_colors)
    cta = args.cta or ""

    seed = random.randint(10_000, 99_999)

    scenes = []
    t = 0.0
    for i, dur in enumerate(durations, start=1):
        start = round(t, 2)
        end = round(t + dur, 2); t = end
        fr = pick(FRAMING)
        cam = pick(CAMERA_MOVES)
        light = pick(LIGHTING)
        trans = pick(TRANSITIONS)

        # Focus this scene on a product point if available
        point = product_points[(i-1) % max(1, len(product_points))] if product_points else ""
        desc = f"{fr} shot in {environment} with {light}. Camera: {cam}. Show: {point or 'hero product/context'}."

        text_overlay = None
        if i == 1 and title:
            text_overlay = {
                "text": title,
                "anim": pick(TEXT_ANIM),
                "start": start + 0.2,
                "end": min(end, start + min(2.0, dur - 0.2)),
                "style": {"weight": "700", "tracking": 1.0}
            }
        elif point:
            text_overlay = {
                "text": point,
                "anim": pick(TEXT_ANIM),
                "start": start + 0.1,
                "end": min(end, start + min(1.5, dur - 0.1)),
                "style": {"weight": "600", "tracking": 0.5}
            }

        scenes.append({
            "id": f"sc{i:02d}",
            "start": start,
            "end": end,
            "duration": dur,
            "environment": environment,
            "time_of_day": "sunset" if "sunset" in environment else "any",
            "framing": fr,
            "camera_move": cam,
            "lighting": light,
            "transition_out": trans if i < n else "none",
            "description": desc,
            "subject_action": "subtle product motion, realistic materials, physically-plausible reflections",
            "text_overlay": text_overlay
        })

    overlays = []
    if cta:
        overlays.append({
            "text": cta,
            "anim": pick(TEXT_ANIM),
            "start": max(0.0, total - 2.5),
            "end": total,
            "position": "bottom",
            "style": {"weight": "700", "bg": "auto-dark", "padding": 12}
        })

    blueprint = {
        "meta": {
            "title": title,
            "created": now_iso(),
            "seed": seed,
            "tool": "ai_video_blueprint.py",
            "goal": goal,
            "vibe": vibe,
            "aspect_ratio": f"{aspect_w}:{aspect_h}",
            "duration_sec": total,
            "brand_colors": brand_cols,
        },
        "audio": {
            "music_mood": pick(MUSIC_MOODS),
            "ducking": True,
            "sfx_notes": "subtle whoosh for transitions, soft clicks for UI beats"
        },
        "render": {
            "resolution": "1080x1920" if (aspect_w, aspect_h)==(9,16) else "custom",
            "fps": 30
        },
        "scenes": scenes,
        "global_overlays": overlays,
        "export_notes": "Use this JSON directly in your AI video prompt, or as a storyboard reference."
    }
    return blueprint

# ------------------------- Outputs -------------------------

def write_json(bp: Dict[str,Any], outdir: str, name: str="blueprint.json") -> str:
    ensure_dir(outdir)
    path = os.path.join(outdir, name)
    with open(path, "w", encoding="utf-8") as f:
        json.dump(bp, f, ensure_ascii=False, indent=2)
    return path

def write_shotlist(bp: Dict[str,Any], outdir: str, name: str="shotlist.csv") -> str:
    ensure_dir(outdir)
    path = os.path.join(outdir, name)
    with open(path, "w", newline="", encoding="utf-8") as f:
        w = csv.writer(f)
        w.writerow(["id","start","end","duration","framing","camera_move","lighting","transition_out","overlay_text"])
        for sc in bp["scenes"]:
            ov = (sc.get("text_overlay") or {}).get("text","")
            w.writerow([sc["id"], sc["start"], sc["end"], sc["duration"], sc["framing"], sc["camera_move"], sc["lighting"], sc["transition_out"], ov])
    return path

def write_srt(bp: Dict[str,Any], outdir: str, name: str="captions.srt") -> str:
    ensure_dir(outdir)
    path = os.path.join(outdir, name)

    def fmt(t: float) -> str:
        hrs = int(t//3600); t -= hrs*3600
        mins = int(t//60); t -= mins*60
        secs = int(t); ms = int(round((t-secs)*1000))
        return f"{hrs:02d}:{mins:02d}:{secs:02d},{ms:03d}"

    lines = []
    idx = 1
    for sc in bp["scenes"]:
        start, end = sc["start"], sc["end"]
        text = (sc.get("text_overlay") or {}).get("text") or sc["description"]
        # keep captions short; you can edit later
        lines.append(str(idx))
        lines.append(f"{fmt(start)} --> {fmt(end)}")
        lines.append(text.strip())
        lines.append("")  # blank line
        idx += 1

    with open(path, "w", encoding="utf-8") as f:
        f.write("\n".join(lines))
    return path

# ------------------------- Wizard -------------------------

def run_wizard() -> argparse.Namespace:
    print("🎬 AI Video Blueprint Wizard (9 quick questions)\n")
    title = input("1) Project title: ").strip() or "Untitled Project"
    goal = input("2) Goal (e.g., product teaser / cinematic scene): ").strip() or "Product teaser"
    product = input("3) Key product/subject points (semicolon ; separated): ").strip()
    environment = input("4) Environment / location (e.g., sunset beach / neon city / studio): ").str

