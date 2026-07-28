# GR00T Whole-Body Control — Local Humanoid Pipeline

Running NVIDIA's **GR00T-WholeBodyControl** (GEAR-SONIC) policy against a Unitree G1 humanoid in **Isaac Sim**, verified headless on cloud GPU and rendered live on a 6GB laptop.

This repo documents a working install + eval path that differs from the upstream README in a few important ways — see [Notes on Version Drift](#notes-on-version-drift) below if you're hitting install errors.

## What This Demonstrates

- Loading the GEAR-SONIC whole-body controller checkpoint (`sonic_release/last.pt`)
- Running a full motion-tracking rollout on a Unitree G1 humanoid inside Isaac Lab / Isaac Sim
- Verifying policy correctness headless (cloud GPU) before attempting rendering
- Rendering the actual result live in the Isaac Sim viewport on consumer hardware (RTX 4050, 6GB VRAM)

## Results

Headless evaluation against the sample checkpoint and motion data:

```
Success Rate: 1.0000000000
Progress Rate: 1.0000000000
mpjpe_l: 17.184   mpjpe_pa: 11.128   (mm)
```

Motion tracked: `walk_forward_amateur_001` — 40.02s, 2002 frames.

## Setup

### 1. Environment

```bash
uv venv --python 3.11 --seed .venv_isaaclab
source .venv_isaaclab/bin/activate
pip install --upgrade pip
```

> **Don't have `uv`?** Install it first — a missing `uv` on PATH fails silently rather than erroring:
> ```bash
> curl -LsSf https://astral.sh/uv/install.sh | sh
> source $HOME/.local/bin/env
> ```

**Before installing anything else, confirm you're actually in the venv:**
```bash
which python
# must point into .../GR00T-WholeBodyControl/.venv_isaaclab/bin/python
# if it doesn't, you're likely still in conda base or system python
```

### 2. Core dependencies

```bash
pip install -U torch==2.7.0 torchvision==0.22.0 --index-url https://download.pytorch.org/whl/cu128
pip install isaaclab[isaacsim,all]==2.3.2.post1 --extra-index-url https://pypi.nvidia.com
pip install torchaudio==2.7.0 --index-url https://download.pytorch.org/whl/cu128 --force-reinstall --no-deps
pip install -e "gear_sonic/[training]"
pip install open3d vector_quantize_pytorch huggingface_hub
```

### 3. Checkpoint and motion data

Place the checkpoint at `sonic_release/last.pt` (with its `config.yaml`), and motion/SMPL sample data under `sample_data/`.

## Running the Evaluation

**Headless (verify policy correctness, no GPU rendering needed):**
```bash
python gear_sonic/eval_agent_trl.py \
    +checkpoint=sonic_release/last.pt \
    +headless=True \
    ++num_envs=1 \
    ++manager_env.observations.policy.enable_corruption=False \
    ++manager_env.observations.tokenizer.enable_corruption=False \
    "++manager_env.commands.motion.motion_lib_cfg.motion_file=sample_data/robot_filtered" \
    "++manager_env.commands.motion.motion_lib_cfg.smpl_motion_file=sample_data/smpl_filtered"
```

**With live viewer (requires a working Vulkan graphics stack — see notes below):**
```bash
python gear_sonic/eval_agent_trl.py \
    +checkpoint=sonic_release/last.pt \
    +headless=False \
    ++num_envs=1 \
    ++manager_env.observations.policy.enable_corruption=False \
    ++manager_env.observations.tokenizer.enable_corruption=False \
    "++manager_env.commands.motion.motion_lib_cfg.motion_file=sample_data/robot_filtered" \
    "++manager_env.commands.motion.motion_lib_cfg.smpl_motion_file=sample_data/smpl_filtered"
```

`num_envs=1` keeps this inside a 6GB VRAM budget. First launch will be slow (shader cache + USD asset parsing) and may trigger an OS "not responding" dialog — this is expected, not a crash, as long as GPU utilization is visibly active.

## Notes on Version Drift

The upstream README pins package versions that no longer resolve cleanly. What's documented above is what actually installs and runs correctly today:

- `Isaac-GR00T` pins Python 3.10 in its README; the repo actually requires **3.12**.
- `GR00T-WholeBodyControl`'s Isaac Sim pin (`isaacsim==4.5.0`) is stale; **`isaaclab[isaacsim,all]==2.3.2.post1`** is the working combination.
- The `[training]` extras don't pin everything transitively — expect to manually add `open3d`, `vector_quantize_pytorch`, and to force-reinstall `torchaudio` to match your CUDA-built `torch` wheel.

## Cloud GPU Rendering Caveat

**A cloud GPU with working CUDA compute is not proof it can render.** Many compute-focused cloud VM images (e.g. GCP's deep-learning images) ship with functioning CUDA but a broken or absent Vulkan userspace. Isaac Sim's physics will run fine headless; the viewport/renderer may fail outright. Verify headless success first, and don't assume `nvidia-smi` working means a GUI/render session will work on the same box.

If you hit this, the fastest path is: verify the checkpoint and policy headless on the cloud GPU, then move rendering to a machine with a known-working desktop GPU/display stack (as done here, on a laptop RTX 4050).

## Acknowledgements

Built on top of NVIDIA's [Isaac-GR00T](https://github.com/NVIDIA/Isaac-GR00T), `GR00T-WholeBodyControl` (GEAR-SONIC), and [Isaac Lab](https://github.com/isaac-sim/IsaacLab).
