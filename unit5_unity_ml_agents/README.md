# Unit 5: An Introduction to Unity ML-Agents 🎮

In this unit, I trained Deep Reinforcement Learning agents inside 3D Unity environments (**SnowballTarget** and **Pyramids**) using *Proximal Policy Optimization (PPO)* and *Curiosity-driven Exploration (RND)*.

## 🎮 Environment & Algorithm

- *Environment:* `SnowballTarget` & `Pyramids` (Unity ML-Agents)
- *Algorithm:* PPO (Proximal Policy Optimization) with Curiosity (RND)
- *Library:* Unity ML-Agents Toolkit (`mlagents`)

## 🧠 Key Concepts Practiced

- *Unity ML-Agents Architecture:* Understanding Brains (Policies), Academy, and Agent observation/action/reward loops in 3D environments.
- *Sparse Reward Environments:* Solving navigation and switch-triggering tasks in **Pyramids** where rewards are delayed.
- *Curiosity-Driven Exploration (RND):* Using Random Network Distillation to generate intrinsic rewards when extrinsic rewards are sparse.
- *Hugging Face Hub Integration:* Exporting trained `.onnx` / `.pt` ML-Agents models and configuration files directly to HF Hub via `mlagents-push-to-hf`.

## 📊 Training Results & Metrics

- *Pyramids Mean Reward:* **[Your Pyramids Reward, e.g., 1.85]** (Benchmark: `>= 1.75`)
- *SnowballTarget Mean Reward:* **[Your SnowballTarget Reward, e.g., 22.0]** (Benchmark: `>= 15` targets hit)
- *Training Timesteps:* `1,000,000` (Completed on Sunday, Nov 29, 2026)

## 🎥 Agent Demo & Model Card

Check out the live model cards and browser demos on Hugging Face:
👉 [Hiten1896/ppo-Pyramids](https://huggingface.co/Hiten1896/ppo-Pyramids)
👉 [Hiten1896/ppo-SnowballTarget](https://huggingface.co/Hiten1896/ppo-SnowballTarget)