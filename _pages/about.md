---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

# About Me
<span class='anchor' id='about-me'></span>

I'm Gawtam, a robotics engineer in Stockholm. I break a problem down to first principles and build a prototype fast to see where it breaks.

At **Systemantics** I built the complete real-time controller for a family of collaborative robots. At **IIT Madras** I led the team that built the first custom battery management system in the Indian Hyperloop scene. In 2026 I built at five AI hackathons. I won the Stockholm hub of the Hack-Nation Global AI Hackathon, took 3rd place at the Vultr Agent Runtime Hackathon and placed 4th at the RAISE Summit in Paris.

I finished my MSc in Systems, Control and Robotics at **KTH** in 2026. My thesis at **ABB Robotics** steered a generative motion model with temporal logic rules, so one model can meet new requirements without retraining. Before that I worked on 3D scene graphs at **Ericsson Research**, where our paper won a Best Paper Award.

If you want to talk about building something, <a href="https://calendly.com/gawtamcr3/gawtam-online" target="_blank">book a quick 15 minute call</a>.


# Building
<span class='anchor' id='building'></span>
<span class='anchor' id='projects'></span>

<div style="display:grid;grid-template-columns:repeat(2,1fr);gap:16px;margin:16px 0;">

<div style="background:#f9fafb;border:1px solid #e5e7eb;border-radius:10px;overflow:hidden;display:flex;">
<div style="background:#e2eff9;flex-shrink:0;width:90px;display:flex;align-items:center;justify-content:center;font-size:36px;">🎙️</div>
<div style="padding:12px 14px;">
<div style="font-weight:700;font-size:13px;color:#111827;margin-bottom:4px;">AI Apprentice, a Voice Agent That Learns from Experts</div>
<div style="font-size:11px;color:#9ca3af;font-weight:500;margin-bottom:6px;">Hack-Nation 7th Global AI Hackathon · ElevenLabs challenge · Oct 2026 · <span style="color:#b45309;font-weight:700;">🏆 Winner, Stockholm hub</span></div>
<div style="font-size:12px;color:#374151;margin-bottom:8px;">It watches an expert's screen, asks why at natural pauses and turns the answers into a map of the process with guardrails. A voice tutor then coaches a new hire and blocks a wrong decision before it is saved.</div>
<div style="display:flex;flex-wrap:wrap;gap:4px;margin-bottom:8px;">
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">Voice Agents</span>
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">ElevenLabs</span>
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">Next.js</span>
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">Claude</span>
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">Gemini</span>
</div>
<a href="https://github.com/gawtamcr/ai-apprentice" target="_blank" style="background:#dbeafe;color:#1e40af;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;text-decoration:none;">Code</a>
</div>
</div>

<div style="background:#f9fafb;border:1px solid #e5e7eb;border-radius:10px;overflow:hidden;display:flex;">
<div style="background:#e2eff9;flex-shrink:0;width:90px;display:flex;align-items:center;justify-content:center;font-size:36px;">⚡</div>
<div style="padding:12px 14px;">
<div style="font-weight:700;font-size:13px;color:#111827;margin-bottom:4px;">WattWitness, Verified Energy Savings</div>
<div style="font-size:11px;color:#9ca3af;font-weight:500;margin-bottom:6px;">Vultr Agent Runtime Hackathon · Stockholm · Nov 2026 · <span style="color:#b45309;font-weight:700;">🥉 3rd place, USD 2,000</span></div>
<div style="font-size:12px;color:#374151;margin-bottom:8px;">Checks whether an energy upgrade really delivered the savings it promised. An AI agent does the auditor's math in locked sandboxes, a second model re-checks every key number, and the run is signed so owner and contractor can both verify it.</div>
<div style="display:flex;flex-wrap:wrap;gap:4px;margin-bottom:8px;">
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">AI Agents</span>
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">Sandboxing</span>
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">FastAPI</span>
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">Docker</span>
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">Vultr</span>
</div>
<a href="https://github.com/AparnaRameshPai/wattwitness" target="_blank" style="background:#dbeafe;color:#1e40af;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;text-decoration:none;">Code</a>
</div>
</div>

<div style="background:#f9fafb;border:1px solid #e5e7eb;border-radius:10px;overflow:hidden;display:flex;">
<div style="background:#e2eff9;flex-shrink:0;width:90px;display:flex;align-items:center;justify-content:center;font-size:36px;">🛠️</div>
<div style="padding:12px 14px;">
<div style="font-weight:700;font-size:13px;color:#111827;margin-bottom:4px;">Fault-Diagnosis Agent for a Self-Driving Car</div>
<div style="font-size:11px;color:#9ca3af;font-weight:500;margin-bottom:6px;">Cursor Hackathon · RAISE Summit, Paris · 2026 · <span style="color:#b45309;font-weight:700;">🏅 4th place</span></div>
<div style="font-size:12px;color:#374151;margin-bottom:8px;">Built with a team of four in about 12 hours. The agent reads the car's live steering signals, diagnoses faults and cites the requirement behind each diagnosis.</div>
<div style="display:flex;flex-wrap:wrap;gap:4px;margin-bottom:8px;">
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">LLM Agents</span>
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">MCP</span>
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">ROS 2</span>
</div>
<a href="https://github.com/gawtamcr/cursor-hack" target="_blank" style="background:#dbeafe;color:#1e40af;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;text-decoration:none;">Code</a>
</div>
</div>

<div style="background:#f9fafb;border:1px solid #e5e7eb;border-radius:10px;overflow:hidden;display:flex;">
<div style="background:#e2eff9;flex-shrink:0;width:90px;display:flex;align-items:center;justify-content:center;font-size:36px;">🦌</div>
<div style="padding:12px 14px;">
<div style="font-weight:700;font-size:13px;color:#111827;margin-bottom:4px;">Never-Repeating Animal Calls for Wildlife Deterrence</div>
<div style="font-size:11px;color:#9ca3af;font-weight:500;margin-bottom:6px;">Norrsken Fixathon Stockholm · Flox physical AI track · Dec 2026</div>
<div style="font-size:12px;color:#374151;margin-bottom:8px;">Animals learn to ignore a deterrent sound they hear every night. My team fine-tuned an open text-to-audio flow model on about 1,100 field recordings, so a short prompt gives a new, realistic call every time.</div>
<div style="display:flex;flex-wrap:wrap;gap:4px;margin-bottom:8px;">
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">Text-to-Audio</span>
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">Flow Matching</span>
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">Fine-Tuning</span>
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">Bioacoustics</span>
</div>
<a href="https://github.com/gawtamcr/flox-fixathon" target="_blank" style="background:#dbeafe;color:#1e40af;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;text-decoration:none;">Code</a>
</div>
</div>

<div style="background:#f9fafb;border:1px solid #e5e7eb;border-radius:10px;overflow:hidden;display:flex;">
<div style="background:#e2eff9;flex-shrink:0;width:90px;display:flex;align-items:center;justify-content:center;font-size:36px;">♟️</div>
<div style="padding:12px 14px;">
<div style="font-weight:700;font-size:13px;color:#111827;margin-bottom:4px;">Chess with a World Action Model</div>
<div style="font-size:11px;color:#9ca3af;font-weight:500;margin-bottom:6px;">ERH Physical AI Hackathon · Zurich · Oct 2026</div>
<div style="font-size:12px;color:#374151;margin-bottom:8px;">My team fine-tuned the FLUX world action model to play chess over one hackathon weekend.</div>
<div style="display:flex;flex-wrap:wrap;gap:4px;margin-bottom:8px;">
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">World Models</span>
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">Fine-Tuning</span>
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">Physical AI</span>
</div>
</div>
</div>

<div style="background:#f9fafb;border:1px solid #e5e7eb;border-radius:10px;overflow:hidden;display:flex;">
<div style="background:#e2eff9;flex-shrink:0;width:90px;display:flex;align-items:center;justify-content:center;">
<img src="./images/proj-systemantics.svg" alt="Systemantics" style="width:90px;height:90px;object-fit:cover;">
</div>
<div style="padding:12px 14px;">
<div style="font-weight:700;font-size:13px;color:#111827;margin-bottom:4px;">Real-Time Controller for Collaborative Robots</div>
<div style="font-size:11px;color:#9ca3af;font-weight:500;margin-bottom:6px;">Systemantics · Bangalore · 2022–2023</div>
<div style="font-size:12px;color:#374151;margin-bottom:8px;">Built the complete system controller from scratch in C++ for the company's cobot range, from motor drivers over CAN to smooth trajectories on a real-time Linux kernel.</div>
<div style="display:flex;flex-wrap:wrap;gap:4px;margin-bottom:8px;">
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">C++</span>
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">ROS2 / MoveIt2</span>
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">SocketCAN / FDCAN</span>
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">Linux PREEMPT RT</span>
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">Behavior Trees</span>
</div>
</div>
</div>

<div style="background:#f9fafb;border:1px solid #e5e7eb;border-radius:10px;overflow:hidden;display:flex;">
<div style="background:#e2eff9;flex-shrink:0;width:90px;display:flex;align-items:center;justify-content:center;font-size:36px;">🔋</div>
<div style="padding:12px 14px;">
<div style="font-weight:700;font-size:13px;color:#111827;margin-bottom:4px;">Battery Pack and BMS for a Hyperloop Pod</div>
<div style="font-size:11px;color:#9ca3af;font-weight:500;margin-bottom:6px;">Avishkar Hyperloop · IIT Madras · 2020–2021</div>
<div style="font-size:12px;color:#374151;margin-bottom:8px;">Led a team of four that built the first custom battery management system in the Indian Hyperloop scene. We kept going through lockdown after two members quit, and won Most Scalable Design from Zeleros.</div>
<div style="display:flex;flex-wrap:wrap;gap:4px;margin-bottom:8px;">
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">Battery Pack Design</span>
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">BMS</span>
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">COMSOL</span>
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">Altium</span>
</div>
</div>
</div>

<div style="background:#f9fafb;border:1px solid #e5e7eb;border-radius:10px;overflow:hidden;display:flex;">
<div style="background:#e2eff9;flex-shrink:0;width:90px;display:flex;align-items:center;justify-content:center;">
<img src="./images/proj-stl-flow.svg" alt="STL Flow Matching" style="width:90px;height:90px;object-fit:cover;">
</div>
<div style="padding:12px 14px;">
<div style="font-weight:700;font-size:13px;color:#111827;margin-bottom:4px;">STL-Guided Flow Matching for Long-Horizon Manipulation</div>
<div style="font-size:11px;color:#9ca3af;font-weight:500;margin-bottom:6px;">MSc Thesis · ABB Robotics · 2026</div>
<div style="font-size:12px;color:#374151;margin-bottom:8px;">Temporal logic rules steer a pretrained generative motion model at inference, so new requirements need no retraining.</div>
<div style="display:flex;flex-wrap:wrap;gap:4px;margin-bottom:8px;">
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">Flow Matching</span>
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">Signal Temporal Logic</span>
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">Manipulation</span>
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">PyTorch</span>
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">MuJoCo</span>
</div>
</div>
</div>

<div style="background:#f9fafb;border:1px solid #e5e7eb;border-radius:10px;overflow:hidden;display:flex;">
<div style="background:#e2eff9;flex-shrink:0;width:90px;display:flex;align-items:center;justify-content:center;">
<img src="./images/proj-semantic-map.svg" alt="Semantic Mapping" style="width:90px;height:90px;object-fit:cover;">
</div>
<div style="padding:12px 14px;">
<div style="font-weight:700;font-size:13px;color:#111827;margin-bottom:8px;">Open-Vocabulary 3D Semantic Mapping + VLA Deployment</div>
<div style="display:flex;flex-wrap:wrap;gap:4px;margin-bottom:8px;">
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">OwlV2</span>
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">SAM</span>
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">CLIP</span>
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">VLA</span>
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">RGB-D</span>
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">PyTorch</span>
</div>
<a href="https://github.com/gawtamcr/eai2025_project" target="_blank" style="background:#dbeafe;color:#1e40af;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;text-decoration:none;">Code</a>
</div>
</div>

<div style="background:#f9fafb;border:1px solid #e5e7eb;border-radius:10px;overflow:hidden;display:flex;">
<div style="background:#e2eff9;flex-shrink:0;width:90px;display:flex;align-items:center;justify-content:center;">
<img src="./images/proj-vlm-dom.svg" alt="Deformable Object Manipulation" style="width:90px;height:90px;object-fit:cover;">
</div>
<div style="padding:12px 14px;">
<div style="font-weight:700;font-size:13px;color:#111827;margin-bottom:8px;">Vision-Language Models for Deformable Object Manipulation</div>
<div style="display:flex;flex-wrap:wrap;gap:4px;margin-bottom:8px;">
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">Vision-Language Models</span>
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">Gemini</span>
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">Qwen</span>
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">Cloth Manipulation</span>
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">Taxonomy</span>
</div>
<a href="https://sites.google.com/view/tax-guided-vlm?pli=1" target="_blank" style="background:#dbeafe;color:#1e40af;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;text-decoration:none;margin-right:5px;">project page</a>
<a href="https://github.com/gawtamcr/vlm-taxonomy" target="_blank" style="background:#dbeafe;color:#1e40af;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;text-decoration:none;">Code</a>
</div>
</div>

<div style="background:#f9fafb;border:1px solid #e5e7eb;border-radius:10px;overflow:hidden;display:flex;">
<div style="background:#e2eff9;flex-shrink:0;width:90px;display:flex;align-items:center;justify-content:center;">
<img src="./images/proj-mapf.svg" alt="Multi-Agent Path Finding" style="width:90px;height:90px;object-fit:cover;">
</div>
<div style="padding:12px 14px;">
<div style="font-weight:700;font-size:13px;color:#111827;margin-bottom:8px;">Multi-Agent Path Finding in Unity3D</div>
<div style="display:flex;flex-wrap:wrap;gap:4px;margin-bottom:8px;">
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">MAPF</span>
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">Conflict-Based Search</span>
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">Hybrid A*</span>
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">Unity3D</span>
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">C#</span>
</div>
<a href="https://github.com/gawtamcr/multi_agent_path_planning" target="_blank" style="background:#dbeafe;color:#1e40af;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;text-decoration:none;">Code</a>
</div>
</div>

<div style="background:#f9fafb;border:1px solid #e5e7eb;border-radius:10px;overflow:hidden;display:flex;">
<div style="background:#e2eff9;flex-shrink:0;width:90px;display:flex;align-items:center;justify-content:center;">
<img src="./images/proj-pacman.svg" alt="Pacman CTF" style="width:90px;height:90px;object-fit:cover;">
</div>
<div style="padding:12px 14px;">
<div style="font-weight:700;font-size:13px;color:#111827;margin-bottom:8px;">RL + Behavior Trees for Pacman Capture-The-Flag</div>
<div style="display:flex;flex-wrap:wrap;gap:4px;margin-bottom:8px;">
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">Reinforcement Learning</span>
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">PPO</span>
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">Behavior Trees</span>
<span style="background:#f3f4f6;color:#374151;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;">Unity ML-Agents</span>
</div>
<a href="https://github.com/gawtamcr/pacman-ctf" target="_blank" style="background:#dbeafe;color:#1e40af;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;text-decoration:none;">Code</a>
</div>
</div>

</div>


# Work Experience
<span class='anchor' id='work-experiences'></span>

<div style="position:relative;padding-left:28px;margin:16px 0;">
<div style="position:absolute;left:8px;top:6px;bottom:6px;width:2px;background:#e5e7eb;border-radius:1px;"></div>

<div style="position:relative;margin-bottom:14px;">
<div style="position:absolute;left:-22px;top:4px;width:10px;height:10px;border-radius:50%;background:#3b82f6;border:2px solid white;box-shadow:0 0 0 2px #3b82f6;"></div>
<div style="font-size:13px;color:#374151;font-weight:600;"><span style="font-size:11px;color:#9ca3af;font-weight:500;">01/2026 – 06/2026</span> · Master's Thesis Researcher · <span style="font-weight:400;">ABB Robotics, Västerås</span></div>
<div style="display:flex;flex-wrap:wrap;gap:4px;margin-top:5px;">
<span style="background:#dbeafe;color:#1e40af;padding:1px 6px;border-radius:3px;font-size:10px;font-weight:600;">🔬 Research</span>
<span style="background:#f3f4f6;color:#374151;padding:1px 7px;border-radius:4px;font-size:11px;font-weight:600;">Flow Matching</span>
<span style="background:#f3f4f6;color:#374151;padding:1px 7px;border-radius:4px;font-size:11px;font-weight:600;">Signal Temporal Logic</span>
<span style="background:#f3f4f6;color:#374151;padding:1px 7px;border-radius:4px;font-size:11px;font-weight:600;">MuJoCo</span>
<span style="background:#f3f4f6;color:#374151;padding:1px 7px;border-radius:4px;font-size:11px;font-weight:600;">PyTorch</span>
</div>
</div>

<div style="position:relative;margin-bottom:14px;">
<div style="position:absolute;left:-22px;top:4px;width:10px;height:10px;border-radius:50%;background:#10b981;border:2px solid white;box-shadow:0 0 0 2px #10b981;"></div>
<div style="font-size:13px;color:#374151;font-weight:600;"><span style="font-size:11px;color:#9ca3af;font-weight:500;">07/2025 – 12/2025</span> · Device Research Intern · <span style="font-weight:400;">Ericsson Research, Lund</span></div>
<div style="display:flex;flex-wrap:wrap;gap:4px;margin-top:5px;">
<span style="background:#d1fae5;color:#065f46;padding:1px 6px;border-radius:3px;font-size:10px;font-weight:600;">🏢 Industry</span>
<span style="background:#f3f4f6;color:#374151;padding:1px 7px;border-radius:4px;font-size:11px;font-weight:600;">3D Scene Graphs</span>
<span style="background:#f3f4f6;color:#374151;padding:1px 7px;border-radius:4px;font-size:11px;font-weight:600;">Instance Segmentation</span>
<span style="background:#f3f4f6;color:#374151;padding:1px 7px;border-radius:4px;font-size:11px;font-weight:600;">RGB-D Inpainting</span>
<span style="background:#f3f4f6;color:#374151;padding:1px 7px;border-radius:4px;font-size:11px;font-weight:600;">Privacy-Preserving</span>
</div>
</div>

<div style="position:relative;margin-bottom:14px;">
<div style="position:absolute;left:-22px;top:4px;width:10px;height:10px;border-radius:50%;background:#3b82f6;border:2px solid white;box-shadow:0 0 0 2px #3b82f6;"></div>
<div style="font-size:13px;color:#374151;font-weight:600;"><span style="font-size:11px;color:#9ca3af;font-weight:500;">01/2025 – 11/2025</span> · Graduate Research Assistant · <span style="font-weight:400;">KTH RPL, Stockholm</span></div>
<div style="display:flex;flex-wrap:wrap;gap:4px;margin-top:5px;">
<span style="background:#dbeafe;color:#1e40af;padding:1px 6px;border-radius:3px;font-size:10px;font-weight:600;">🔬 Research</span>
<span style="background:#f3f4f6;color:#374151;padding:1px 7px;border-radius:4px;font-size:11px;font-weight:600;">Vision-Language Models</span>
<span style="background:#f3f4f6;color:#374151;padding:1px 7px;border-radius:4px;font-size:11px;font-weight:600;">Deformable Manipulation</span>
<span style="background:#f3f4f6;color:#374151;padding:1px 7px;border-radius:4px;font-size:11px;font-weight:600;">Taxonomy</span>
<span style="background:#f3f4f6;color:#374151;padding:1px 7px;border-radius:4px;font-size:11px;font-weight:600;">IROS 2025</span>
</div>
</div>

<div style="position:relative;margin-bottom:14px;">
<div style="position:absolute;left:-22px;top:4px;width:10px;height:10px;border-radius:50%;background:#8b5cf6;border:2px solid white;box-shadow:0 0 0 2px #8b5cf6;"></div>
<div style="font-size:13px;color:#374151;font-weight:600;"><span style="font-size:11px;color:#9ca3af;font-weight:500;">01/2024 – 05/2024</span> · Dual Degree Project · <span style="font-weight:400;">INSPIRE Lab, IIT Madras</span></div>
<div style="display:flex;flex-wrap:wrap;gap:4px;margin-top:5px;">
<span style="background:#ede9fe;color:#4c1d95;padding:1px 6px;border-radius:3px;font-size:10px;font-weight:600;">🎓 Academic</span>
<span style="background:#f3f4f6;color:#374151;padding:1px 7px;border-radius:4px;font-size:11px;font-weight:600;">COLMAP</span>
<span style="background:#f3f4f6;color:#374151;padding:1px 7px;border-radius:4px;font-size:11px;font-weight:600;">Structure from Motion</span>
<span style="background:#f3f4f6;color:#374151;padding:1px 7px;border-radius:4px;font-size:11px;font-weight:600;">ROS</span>
<span style="background:#f3f4f6;color:#374151;padding:1px 7px;border-radius:4px;font-size:11px;font-weight:600;">MoveIt</span>
</div>
</div>

<div style="position:relative;margin-bottom:14px;">
<div style="position:absolute;left:-22px;top:4px;width:10px;height:10px;border-radius:50%;background:#8b5cf6;border:2px solid white;box-shadow:0 0 0 2px #8b5cf6;"></div>
<div style="font-size:13px;color:#374151;font-weight:600;"><span style="font-size:11px;color:#9ca3af;font-weight:500;">08/2023 – 11/2023</span> · Graduate Teaching Assistant · <span style="font-weight:400;">IIT Madras</span></div>
<div style="display:flex;flex-wrap:wrap;gap:4px;margin-top:5px;">
<span style="background:#ede9fe;color:#4c1d95;padding:1px 6px;border-radius:3px;font-size:10px;font-weight:600;">🎓 Academic</span>
<span style="background:#f3f4f6;color:#374151;padding:1px 7px;border-radius:4px;font-size:11px;font-weight:600;">Field &amp; Service Robotics</span>
<span style="background:#f3f4f6;color:#374151;padding:1px 7px;border-radius:4px;font-size:11px;font-weight:600;">ROS</span>
<span style="background:#f3f4f6;color:#374151;padding:1px 7px;border-radius:4px;font-size:11px;font-weight:600;">CoppeliaSim</span>
<span style="background:#f3f4f6;color:#374151;padding:1px 7px;border-radius:4px;font-size:11px;font-weight:600;">40 students</span>
</div>
</div>

<div style="position:relative;margin-bottom:14px;">
<div style="position:absolute;left:-22px;top:4px;width:10px;height:10px;border-radius:50%;background:#10b981;border:2px solid white;box-shadow:0 0 0 2px #10b981;"></div>
<div style="font-size:13px;color:#374151;font-weight:600;"><span style="font-size:11px;color:#9ca3af;font-weight:500;">12/2022 – 07/2023</span> · Graduate Robotics Intern · <span style="font-weight:400;">Systemantics India, Bangalore</span></div>
<div style="display:flex;flex-wrap:wrap;gap:4px;margin-top:5px;">
<span style="background:#d1fae5;color:#065f46;padding:1px 6px;border-radius:3px;font-size:10px;font-weight:600;">🏢 Industry</span>
<span style="background:#f3f4f6;color:#374151;padding:1px 7px;border-radius:4px;font-size:11px;font-weight:600;">C++</span>
<span style="background:#f3f4f6;color:#374151;padding:1px 7px;border-radius:4px;font-size:11px;font-weight:600;">ROS2 / MoveIt2</span>
<span style="background:#f3f4f6;color:#374151;padding:1px 7px;border-radius:4px;font-size:11px;font-weight:600;">SocketCAN / FDCAN</span>
<span style="background:#f3f4f6;color:#374151;padding:1px 7px;border-radius:4px;font-size:11px;font-weight:600;">Linux PREEMPT RT</span>
<span style="background:#f3f4f6;color:#374151;padding:1px 7px;border-radius:4px;font-size:11px;font-weight:600;">Behavior Trees</span>
<span style="background:#f3f4f6;color:#374151;padding:1px 7px;border-radius:4px;font-size:11px;font-weight:600;">Gazebo</span>
</div>
</div>

<div style="position:relative;margin-bottom:14px;">
<div style="position:absolute;left:-22px;top:4px;width:10px;height:10px;border-radius:50%;background:#3b82f6;border:2px solid white;box-shadow:0 0 0 2px #3b82f6;"></div>
<div style="font-size:13px;color:#374151;font-weight:600;"><span style="font-size:11px;color:#9ca3af;font-weight:500;">09/2021 – 04/2022</span> · Young Research Fellow · <span style="font-weight:400;">IIT Madras</span></div>
<div style="display:flex;flex-wrap:wrap;gap:4px;margin-top:5px;">
<span style="background:#dbeafe;color:#1e40af;padding:1px 6px;border-radius:3px;font-size:10px;font-weight:600;">🔬 Research</span>
<span style="background:#f3f4f6;color:#374151;padding:1px 7px;border-radius:4px;font-size:11px;font-weight:600;">UAV</span>
<span style="background:#f3f4f6;color:#374151;padding:1px 7px;border-radius:4px;font-size:11px;font-weight:600;">Motion Planning</span>
<span style="background:#f3f4f6;color:#374151;padding:1px 7px;border-radius:4px;font-size:11px;font-weight:600;">Obstacle Avoidance</span>
<span style="background:#f3f4f6;color:#374151;padding:1px 7px;border-radius:4px;font-size:11px;font-weight:600;">Proportional Navigation</span>
</div>
</div>

<div style="position:relative;margin-bottom:14px;">
<div style="position:absolute;left:-22px;top:4px;width:10px;height:10px;border-radius:50%;background:#10b981;border:2px solid white;box-shadow:0 0 0 2px #10b981;"></div>
<div style="font-size:13px;color:#374151;font-weight:600;"><span style="font-size:11px;color:#9ca3af;font-weight:500;">06/2021 – 07/2021</span> · Robotics Intern · <span style="font-weight:400;">Yaskawa, Gurgaon</span></div>
<div style="display:flex;flex-wrap:wrap;gap:4px;margin-top:5px;">
<span style="background:#d1fae5;color:#065f46;padding:1px 6px;border-radius:3px;font-size:10px;font-weight:600;">🏢 Industry</span>
<span style="background:#f3f4f6;color:#374151;padding:1px 7px;border-radius:4px;font-size:11px;font-weight:600;">MotoSim</span>
<span style="background:#f3f4f6;color:#374151;padding:1px 7px;border-radius:4px;font-size:11px;font-weight:600;">3D Palletizing</span>
<span style="background:#f3f4f6;color:#374151;padding:1px 7px;border-radius:4px;font-size:11px;font-weight:600;">C++</span>
</div>
</div>

<div style="position:relative;margin-bottom:14px;">
<div style="position:absolute;left:-22px;top:4px;width:10px;height:10px;border-radius:50%;background:#10b981;border:2px solid white;box-shadow:0 0 0 2px #10b981;"></div>
<div style="font-size:13px;color:#374151;font-weight:600;"><span style="font-size:11px;color:#9ca3af;font-weight:500;">06/2021 – 07/2021</span> · MOT Research Intern · <span style="font-weight:400;">Blurgs Research Labs, Remote</span></div>
<div style="display:flex;flex-wrap:wrap;gap:4px;margin-top:5px;">
<span style="background:#d1fae5;color:#065f46;padding:1px 6px;border-radius:3px;font-size:10px;font-weight:600;">🏢 Industry</span>
<span style="background:#f3f4f6;color:#374151;padding:1px 7px;border-radius:4px;font-size:11px;font-weight:600;">SiamMOT</span>
<span style="background:#f3f4f6;color:#374151;padding:1px 7px;border-radius:4px;font-size:11px;font-weight:600;">FairMOT</span>
<span style="background:#f3f4f6;color:#374151;padding:1px 7px;border-radius:4px;font-size:11px;font-weight:600;">Multi-Object Tracking</span>
<span style="background:#f3f4f6;color:#374151;padding:1px 7px;border-radius:4px;font-size:11px;font-weight:600;">Surveillance</span>
</div>
</div>

<div style="position:relative;margin-bottom:14px;">
<div style="position:absolute;left:-22px;top:4px;width:10px;height:10px;border-radius:50%;background:#8b5cf6;border:2px solid white;box-shadow:0 0 0 2px #8b5cf6;"></div>
<div style="font-size:13px;color:#374151;font-weight:600;"><span style="font-size:11px;color:#9ca3af;font-weight:500;">10/2020 – 06/2021</span> · Power Systems Engineer · <span style="font-weight:400;">Avishkar Hyperloop, IIT Madras</span></div>
<div style="display:flex;flex-wrap:wrap;gap:4px;margin-top:5px;">
<span style="background:#ede9fe;color:#4c1d95;padding:1px 6px;border-radius:3px;font-size:10px;font-weight:600;">🎓 Academic</span>
<span style="background:#f3f4f6;color:#374151;padding:1px 7px;border-radius:4px;font-size:11px;font-weight:600;">Battery Pack Design</span>
<span style="background:#f3f4f6;color:#374151;padding:1px 7px;border-radius:4px;font-size:11px;font-weight:600;">Thermal Management</span>
<span style="background:#f3f4f6;color:#374151;padding:1px 7px;border-radius:4px;font-size:11px;font-weight:600;">BMS</span>
<span style="background:#f3f4f6;color:#374151;padding:1px 7px;border-radius:4px;font-size:11px;font-weight:600;">Fusion360</span>
<span style="background:#f3f4f6;color:#374151;padding:1px 7px;border-radius:4px;font-size:11px;font-weight:600;">ANSYS</span>
</div>
</div>

<div style="position:relative;margin-bottom:14px;">
<div style="position:absolute;left:-22px;top:4px;width:10px;height:10px;border-radius:50%;background:#10b981;border:2px solid white;box-shadow:0 0 0 2px #10b981;"></div>
<div style="font-size:13px;color:#374151;font-weight:600;"><span style="font-size:11px;color:#9ca3af;font-weight:500;">05/2020 – 08/2020</span> · Software Development Intern · <span style="font-weight:400;">Imaginate Software Labs, Remote</span></div>
<div style="display:flex;flex-wrap:wrap;gap:4px;margin-top:5px;">
<span style="background:#d1fae5;color:#065f46;padding:1px 6px;border-radius:3px;font-size:10px;font-weight:600;">🏢 Industry</span>
<span style="background:#f3f4f6;color:#374151;padding:1px 7px;border-radius:4px;font-size:11px;font-weight:600;">Unity3D</span>
<span style="background:#f3f4f6;color:#374151;padding:1px 7px;border-radius:4px;font-size:11px;font-weight:600;">C#</span>
<span style="background:#f3f4f6;color:#374151;padding:1px 7px;border-radius:4px;font-size:11px;font-weight:600;">Autodesk Forge</span>
<span style="background:#f3f4f6;color:#374151;padding:1px 7px;border-radius:4px;font-size:11px;font-weight:600;">VR</span>
</div>
</div>

</div>


# News
<span class='anchor' id='news'></span>

<div style="position:relative;padding-left:28px;margin:16px 0;">
<div style="position:absolute;left:8px;top:6px;bottom:6px;width:2px;background:#e5e7eb;border-radius:1px;"></div>

<div style="position:relative;margin-bottom:14px;">
<div style="position:absolute;left:-22px;top:4px;width:10px;height:10px;border-radius:50%;background:#10b981;border:2px solid white;box-shadow:0 0 0 2px #10b981;"></div>
<div><span style="font-size:11px;color:#9ca3af;font-weight:500;">2026.12</span>&nbsp;<span style="background:#d1fae5;color:#065f46;padding:1px 6px;border-radius:3px;font-size:10px;font-weight:600;">🛠️ Build</span></div>
<div style="margin-top:3px;font-size:13px;color:#374151;">At the <strong>Norrsken Fixathon</strong> in Stockholm, my team built never-repeating animal calls for wildlife deterrence on the Flox physical AI track.</div>
</div>

<div style="position:relative;margin-bottom:14px;">
<div style="position:absolute;left:-22px;top:4px;width:10px;height:10px;border-radius:50%;background:#f59e0b;border:2px solid white;box-shadow:0 0 0 2px #f59e0b;"></div>
<div><span style="font-size:11px;color:#9ca3af;font-weight:500;">2026.11</span>&nbsp;<span style="background:#fef3c7;color:#78350f;padding:1px 6px;border-radius:3px;font-size:10px;font-weight:600;">🏆 Award</span></div>
<div style="margin-top:3px;font-size:13px;color:#374151;">Took 3rd place and USD 2,000 at the <strong>Vultr Agent Runtime Hackathon</strong> in Stockholm with WattWitness, which checks whether an energy upgrade really saved what it promised.</div>
</div>

<div style="position:relative;margin-bottom:14px;">
<div style="position:absolute;left:-22px;top:4px;width:10px;height:10px;border-radius:50%;background:#10b981;border:2px solid white;box-shadow:0 0 0 2px #10b981;"></div>
<div><span style="font-size:11px;color:#9ca3af;font-weight:500;">2026.10</span>&nbsp;<span style="background:#d1fae5;color:#065f46;padding:1px 6px;border-radius:3px;font-size:10px;font-weight:600;">🛠️ Build</span></div>
<div style="margin-top:3px;font-size:13px;color:#374151;">At the <strong>ERH Physical AI Hackathon</strong> in Zurich, my team fine-tuned the FLUX world action model to play chess.</div>
</div>

<div style="position:relative;margin-bottom:14px;">
<div style="position:absolute;left:-22px;top:4px;width:10px;height:10px;border-radius:50%;background:#10b981;border:2px solid white;box-shadow:0 0 0 2px #10b981;"></div>
<div><span style="font-size:11px;color:#9ca3af;font-weight:500;">2026.10</span>&nbsp;<span style="background:#d1fae5;color:#065f46;padding:1px 6px;border-radius:3px;font-size:10px;font-weight:600;">🛠️ Build</span></div>
<div style="margin-top:3px;font-size:13px;color:#374151;">Won the Stockholm hub of the <strong>Hack-Nation 7th Global AI Hackathon</strong> with AI Apprentice, on the ElevenLabs challenge.</div>
</div>

<div style="position:relative;margin-bottom:14px;">
<div style="position:absolute;left:-22px;top:4px;width:10px;height:10px;border-radius:50%;background:#3b82f6;border:2px solid white;box-shadow:0 0 0 2px #3b82f6;"></div>
<div><span style="font-size:11px;color:#9ca3af;font-weight:500;">2026.09</span>&nbsp;<span style="background:#dbeafe;color:#1e40af;padding:1px 6px;border-radius:3px;font-size:10px;font-weight:600;">📄 Paper</span></div>
<div style="margin-top:3px;font-size:13px;color:#374151;">Presented our privacy-aware 3D scene graph work at the <strong>ECCV 2026 PFATCV</strong> workshop in Malmö. The paper is also accepted as a full paper at an <strong>ICPR 2026</strong> workshop.</div>
</div>

<div style="position:relative;margin-bottom:14px;">
<div style="position:absolute;left:-22px;top:4px;width:10px;height:10px;border-radius:50%;background:#8b5cf6;border:2px solid white;box-shadow:0 0 0 2px #8b5cf6;"></div>
<div><span style="font-size:11px;color:#9ca3af;font-weight:500;">2026.06</span>&nbsp;<span style="background:#ede9fe;color:#4c1d95;padding:1px 6px;border-radius:3px;font-size:10px;font-weight:600;">🎓 Milestone</span></div>
<div style="margin-top:3px;font-size:13px;color:#374151;">Completed my MSc at <strong>KTH</strong> and my thesis at <strong>ABB Robotics</strong> on generative motion planning guided by temporal logic.</div>
</div>

<div style="position:relative;margin-bottom:14px;">
<div style="position:absolute;left:-22px;top:4px;width:10px;height:10px;border-radius:50%;background:#f59e0b;border:2px solid white;box-shadow:0 0 0 2px #f59e0b;"></div>
<div><span style="font-size:11px;color:#9ca3af;font-weight:500;">2026.05</span>&nbsp;<span style="background:#fef3c7;color:#78350f;padding:1px 6px;border-radius:3px;font-size:10px;font-weight:600;">🏆 Award</span></div>
<div style="margin-top:3px;font-size:13px;color:#374151;">Our 3D scene graph paper won <strong>Best Paper Award (Long Oral)</strong> at <strong>IMPROVE 2026</strong>.</div>
</div>

<div style="position:relative;margin-bottom:14px;">
<div style="position:absolute;left:-22px;top:4px;width:10px;height:10px;border-radius:50%;background:#3b82f6;border:2px solid white;box-shadow:0 0 0 2px #3b82f6;"></div>
<div><span style="font-size:11px;color:#9ca3af;font-weight:500;">2026.01</span>&nbsp;<span style="background:#dbeafe;color:#1e40af;padding:1px 6px;border-radius:3px;font-size:10px;font-weight:600;">👔 Position</span></div>
<div style="margin-top:3px;font-size:13px;color:#374151;">Started Master's Thesis research at <strong>ABB Robotics</strong>, focusing on generative models for safe long-horizon manipulation under formal specifications.</div>
</div>

<div style="position:relative;margin-bottom:14px;">
<div style="position:absolute;left:-22px;top:4px;width:10px;height:10px;border-radius:50%;background:#3b82f6;border:2px solid white;box-shadow:0 0 0 2px #3b82f6;"></div>
<div><span style="font-size:11px;color:#9ca3af;font-weight:500;">2025.10</span>&nbsp;<span style="background:#dbeafe;color:#1e40af;padding:1px 6px;border-radius:3px;font-size:10px;font-weight:600;">📄 Paper</span></div>
<div style="margin-top:3px;font-size:13px;color:#374151;">Presented our work on taxonomy-guided vision-language models at the <strong>IROS 2025 ROMADO</strong> workshop.</div>
</div>

<div style="position:relative;margin-bottom:14px;">
<div style="position:absolute;left:-22px;top:4px;width:10px;height:10px;border-radius:50%;background:#10b981;border:2px solid white;box-shadow:0 0 0 2px #10b981;"></div>
<div><span style="font-size:11px;color:#9ca3af;font-weight:500;">2025.07</span>&nbsp;<span style="background:#d1fae5;color:#065f46;padding:1px 6px;border-radius:3px;font-size:10px;font-weight:600;">👔 Position</span></div>
<div style="margin-top:3px;font-size:13px;color:#374151;">Joined Device Research Internship analyzing 3D Scene Graphs at <strong>Ericsson Research</strong> in Lund, Sweden.</div>
</div>

<div style="position:relative;margin-bottom:14px;">
<div style="position:absolute;left:-22px;top:4px;width:10px;height:10px;border-radius:50%;background:#8b5cf6;border:2px solid white;box-shadow:0 0 0 2px #8b5cf6;"></div>
<div><span style="font-size:11px;color:#9ca3af;font-weight:500;">2024.08</span>&nbsp;<span style="background:#ede9fe;color:#4c1d95;padding:1px 6px;border-radius:3px;font-size:10px;font-weight:600;">🎓 Milestone</span></div>
<div style="margin-top:3px;font-size:13px;color:#374151;">Started Master of Science in Systems, Controls, and Robotics at <strong>KTH Royal Institute of Technology</strong>.</div>
</div>

<div style="position:relative;margin-bottom:14px;">
<div style="position:absolute;left:-22px;top:4px;width:10px;height:10px;border-radius:50%;background:#8b5cf6;border:2px solid white;box-shadow:0 0 0 2px #8b5cf6;"></div>
<div><span style="font-size:11px;color:#9ca3af;font-weight:500;">2024.05</span>&nbsp;<span style="background:#ede9fe;color:#4c1d95;padding:1px 6px;border-radius:3px;font-size:10px;font-weight:600;">🎓 Milestone</span></div>
<div style="margin-top:3px;font-size:13px;color:#374151;">Graduated with Dual Degree in Engineering Design and Robotics at <strong>IIT Madras</strong>, concluding a thesis on Structure from Motion using COLMAP.</div>
</div>

</div>


# Publications
<span class='anchor' id='publications'></span>

<p style="font-size:13px;color:#374151;margin-bottom:16px;"><em>For the full publication list, see my <a href="https://scholar.google.com/citations?user=Qy-ByYcAAAAJ&hl=en" target="_blank">Google Scholar</a>.</em></p>

<table style="MARGIN-BOTTOM: 10px; FONT-SIZE: 13px; BORDER-COLLAPSE: collapse; TEXT-ALIGN: left; WIDTH: 98%; BACKGROUND-COLOR: #f6fbfe">
  <tbody>
  <tr>
    <td class="left" style="FONT-SIZE: 10px; TEXT-ALIGN: center; WIDTH: 110px; BACKGROUND-COLOR: #e2eff9; padding:8px;">
      <a href="https://openreview.net/pdf?id=ZENyCqjkxa" target="_blank">
        <img src="./images/pdf.png" width="100" height="100">
      </a>
    </td>
    <td style="padding:10px 14px;">
      <span style="font-weight:700;font-size:13px;">Scene Understanding in Deformable Object Manipulation via Taxonomy-Guided Vision-Language Models</span>
      <br><span style="font-size:12px;color:#374151;"><b>Gawtam Chithra Ramesh</b>, David Blanco-Mulero, Yifei Dong, Júlia Borràs Sol, Carme Torras, Florian T. Pokorny</span>
      <br><em style="font-size:12px;">IROS 2025 ROMADO Workshop</em>
      <br style="margin-top:6px;">
      <a href="https://openreview.net/pdf?id=ZENyCqjkxa" target="_blank" style="background:#dbeafe;color:#1e40af;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;text-decoration:none;margin:4px 3px 0 0;display:inline-block;">paper</a>
      <a href="https://sites.google.com/view/tax-guided-vlm?pli=1" target="_blank" style="background:#dbeafe;color:#1e40af;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;text-decoration:none;margin:4px 3px 0 0;display:inline-block;">project page</a>
      <a href="https://github.com/gawtamcr/vlm-taxonomy" target="_blank" style="background:#dbeafe;color:#1e40af;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;text-decoration:none;margin:4px 3px 0 0;display:inline-block;">code</a>
    </td>
  </tr>
  </tbody>
</table>

<table style="MARGIN-BOTTOM: 10px; FONT-SIZE: 13px; BORDER-COLLAPSE: collapse; TEXT-ALIGN: left; WIDTH: 98%; BACKGROUND-COLOR: #f6fbfe">
  <tbody>
  <tr>
    <td class="left" style="FONT-SIZE: 10px; TEXT-ALIGN: center; WIDTH: 110px; BACKGROUND-COLOR: #e2eff9; padding:8px;">
      <a href="https://www.researchgate.net/publication/417269313_Robust_Object-layer_Construction_of_3D_Scene_Graphs_Using_Instance_Segmentation" target="_blank">
        <img src="./images/pdf.png" width="100" height="100">
      </a>
    </td>
    <td style="padding:10px 14px;">
      <span style="font-weight:700;font-size:13px;">Robust Object-layer Construction of 3D Scene Graphs Using Instance Segmentation</span>
      <br><span style="font-size:12px;color:#374151;"> <b>Gawtam Chithra Ramesh</b>, Püren Güler, Hiba Alqaysi, Marcus Valtonen Örnhag, Héctor Caltenco, and Erdal Akin </span>
      <br><em style="font-size:12px;">IMPROVE 2026</em>
      <br style="margin-top:6px;">
      <a href="https://www.researchgate.net/publication/417269313_Robust_Object-layer_Construction_of_3D_Scene_Graphs_Using_Instance_Segmentation" target="_blank" style="background:#dbeafe;color:#1e40af;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;text-decoration:none;margin:4px 3px 0 0;display:inline-block;">paper</a>
      <span style="background:#fef3c7;color:#78350f;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;display:inline-block;margin:4px 3px 0 0;">🏆 Best Paper Award · Long Oral</span>
      <!-- <br><span style="font-size:12px;color:#6b7280;margin-top:4px;display:block;">[GAWTAM_TO_FILL: 1–2 sentence description of the paper]</span> -->
    </td>
  </tr>
  </tbody>
</table>

<table style="MARGIN-BOTTOM: 10px; FONT-SIZE: 13px; BORDER-COLLAPSE: collapse; TEXT-ALIGN: left; WIDTH: 98%; BACKGROUND-COLOR: #f6fbfe">
  <tbody>
  <tr>
    <td class="left" style="FONT-SIZE: 10px; TEXT-ALIGN: center; WIDTH: 110px; BACKGROUND-COLOR: #e2eff9; padding:8px;">
      <a href="https://link.springer.com/chapter/10.1007/978-3-032-39388-3_2" target="_blank">
        <img src="./images/pdf.png" width="100" height="100">
      </a>
    </td>
    <td style="padding:10px 14px;">
      <span style="font-weight:700;font-size:13px;">Synchronized RGB-D Inpainting for Privacy-Aware 3D Scene Graph Construction</span>
      <br><span style="font-size:12px;color:#374151;"><b>Gawtam Chithra Ramesh</b>, Püren Güler, Hiba Alqaysi, Marcus Valtonen Örnhag, Héctor Caltenco, Kayode Sakariyah Adewole, and Erdal Akin </span>
      <br><em style="font-size:12px;">ICPR 2026 Workshop PIDM4HCPS (full paper). Also presented at the ECCV 2026 Workshop PFATCV, Malmö.</em>
      <br style="margin-top:6px;">
      <a href="https://link.springer.com/chapter/10.1007/978-3-032-39388-3_2" target="_blank" style="background:#dbeafe;color:#1e40af;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;text-decoration:none;margin:4px 3px 0 0;display:inline-block;">paper</a>
      <a href="https://fd301.github.io/PFATCV26ECCV/" target="_blank" style="background:#dbeafe;color:#1e40af;padding:2px 7px;border-radius:4px;font-size:11px;font-weight:600;text-decoration:none;margin:4px 3px 0 0;display:inline-block;">ECCV workshop</a>
      <!-- <br><span style="font-size:12px;color:#6b7280;margin-top:4px;display:block;">[GAWTAM_TO_FILL: 1–2 sentence description of the paper]</span> -->
    </td>
  </tr>
  </tbody>
</table>


# Honors and Awards
<span class='anchor' id='honors-and-awards'></span>

<div style="display:flex;flex-direction:column;gap:10px;margin:16px 0;">

<div style="background:#fffbeb;border-left:4px solid #f59e0b;border-radius:6px;padding:12px 16px;display:flex;align-items:center;gap:12px;">
<span style="font-size:20px;line-height:1;">🏆</span>
<span style="font-size:13px;color:#374151;font-weight:500;"><strong>Best Paper Award (Long Oral)</strong>, IMPROVE 2026, for "Robust Object-layer Construction of 3D Scene Graphs Using Instance Segmentation"</span>
</div>

<div style="background:#fffbeb;border-left:4px solid #f59e0b;border-radius:6px;padding:12px 16px;display:flex;align-items:center;gap:12px;">
<span style="font-size:20px;line-height:1;">🏆</span>
<span style="font-size:13px;color:#374151;font-weight:500;"><strong>Winner, Stockholm hub</strong>, Hack-Nation 7th Global AI Hackathon, ElevenLabs challenge, with AI Apprentice (2026)</span>
</div>

<div style="background:#fffbeb;border-left:4px solid #f59e0b;border-radius:6px;padding:12px 16px;display:flex;align-items:center;gap:12px;">
<span style="font-size:20px;line-height:1;">🥉</span>
<span style="font-size:13px;color:#374151;font-weight:500;"><strong>3rd place and USD 2,000</strong>, Vultr Agent Runtime Hackathon, Stockholm, with WattWitness (2026)</span>
</div>

<div style="background:#fffbeb;border-left:4px solid #f59e0b;border-radius:6px;padding:12px 16px;display:flex;align-items:center;gap:12px;">
<span style="font-size:20px;line-height:1;">🏅</span>
<span style="font-size:13px;color:#374151;font-weight:500;"><strong>4th place</strong>, Cursor hackathon at the RAISE Summit, Paris (2026)</span>
</div>

<div style="background:#fffbeb;border-left:4px solid #f59e0b;border-radius:6px;padding:12px 16px;display:flex;align-items:center;gap:12px;">
<span style="font-size:20px;line-height:1;">🏆</span>
<span style="font-size:13px;color:#374151;font-weight:500;"><strong>IIT Madras Young Research Fellowship</strong>, selected among top 30 of 800+ students based on research potential (2021)</span>
</div>

<div style="background:#fffbeb;border-left:4px solid #00b100;border-radius:6px;padding:12px 16px;display:flex;align-items:center;gap:12px;">
<span style="font-size:20px;line-height:1;">🥇</span>
<span style="font-size:13px;color:#374151;font-weight:500;"><strong>"Most Scalable Design" Award by Zeleros</strong> (Spanish Hyperloop company); top 24 teams at European Hyperloop Week, Valencia (2021)</span>
</div>

<div style="background:#f9fafb;border-left:4px solid #9ca3af;border-radius:6px;padding:12px 16px;display:flex;align-items:center;gap:12px;">
<span style="font-size:20px;line-height:1;">🎖️</span>
<span style="font-size:13px;color:#374151;font-weight:500;">Secured 99.10 percentile in JEE Mains (1.5M candidates), 97.64 percentile in JEE Advanced, and AIR 52 in UCEED (50k candidates).</span>
</div>

</div>


# Skills
<span class='anchor' id='skills'></span>

<div style="display:grid;grid-template-columns:repeat(auto-fill,minmax(260px,1fr));gap:12px;margin:16px 0;">

<div style="background:#f9fafb;border:1px solid #e5e7eb;border-radius:8px;padding:12px 16px;">
<div style="font-size:12px;font-weight:700;color:#374151;margin-bottom:8px;text-transform:uppercase;letter-spacing:0.05em;">Languages</div>
<div style="display:flex;flex-wrap:wrap;gap:5px;">
<span style="background:#dbeafe;color:#1e40af;padding:2px 8px;border-radius:4px;font-size:12px;font-weight:600;">Python</span>
<span style="background:#dbeafe;color:#1e40af;padding:2px 8px;border-radius:4px;font-size:12px;font-weight:600;">C++</span>
<span style="background:#dbeafe;color:#1e40af;padding:2px 8px;border-radius:4px;font-size:12px;font-weight:600;">C</span>
<span style="background:#dbeafe;color:#1e40af;padding:2px 8px;border-radius:4px;font-size:12px;font-weight:600;">C#</span>
</div>
</div>

<div style="background:#f9fafb;border:1px solid #e5e7eb;border-radius:8px;padding:12px 16px;">
<div style="font-size:12px;font-weight:700;color:#374151;margin-bottom:8px;text-transform:uppercase;letter-spacing:0.05em;">Robotics</div>
<div style="display:flex;flex-wrap:wrap;gap:5px;">
<span style="background:#d1fae5;color:#065f46;padding:2px 8px;border-radius:4px;font-size:12px;font-weight:600;">ROS2</span>
<span style="background:#d1fae5;color:#065f46;padding:2px 8px;border-radius:4px;font-size:12px;font-weight:600;">MuJoCo</span>
<span style="background:#d1fae5;color:#065f46;padding:2px 8px;border-radius:4px;font-size:12px;font-weight:600;">PyBullet</span>
<span style="background:#d1fae5;color:#065f46;padding:2px 8px;border-radius:4px;font-size:12px;font-weight:600;">Unity3D</span>
<span style="background:#d1fae5;color:#065f46;padding:2px 8px;border-radius:4px;font-size:12px;font-weight:600;">CoppeliaSim</span>
<span style="background:#d1fae5;color:#065f46;padding:2px 8px;border-radius:4px;font-size:12px;font-weight:600;">MATLAB</span>
<span style="background:#d1fae5;color:#065f46;padding:2px 8px;border-radius:4px;font-size:12px;font-weight:600;">Gazebo</span>
<span style="background:#d1fae5;color:#065f46;padding:2px 8px;border-radius:4px;font-size:12px;font-weight:600;">MoveIt</span>
</div>
</div>

<div style="background:#f9fafb;border:1px solid #e5e7eb;border-radius:8px;padding:12px 16px;">
<div style="font-size:12px;font-weight:700;color:#374151;margin-bottom:8px;text-transform:uppercase;letter-spacing:0.05em;">ML / DL</div>
<div style="display:flex;flex-wrap:wrap;gap:5px;">
<span style="background:#ede9fe;color:#4c1d95;padding:2px 8px;border-radius:4px;font-size:12px;font-weight:600;">PyTorch</span>
<span style="background:#ede9fe;color:#4c1d95;padding:2px 8px;border-radius:4px;font-size:12px;font-weight:600;">JAX</span>
<span style="background:#ede9fe;color:#4c1d95;padding:2px 8px;border-radius:4px;font-size:12px;font-weight:600;">OpenCV</span>
<span style="background:#ede9fe;color:#4c1d95;padding:2px 8px;border-radius:4px;font-size:12px;font-weight:600;">W&amp;B</span>
<span style="background:#ede9fe;color:#4c1d95;padding:2px 8px;border-radius:4px;font-size:12px;font-weight:600;">CUDA</span>
<span style="background:#ede9fe;color:#4c1d95;padding:2px 8px;border-radius:4px;font-size:12px;font-weight:600;">YOLO</span>
<span style="background:#ede9fe;color:#4c1d95;padding:2px 8px;border-radius:4px;font-size:12px;font-weight:600;">Unity ML-Agents</span>
</div>
</div>

<div style="background:#f9fafb;border:1px solid #e5e7eb;border-radius:8px;padding:12px 16px;">
<div style="font-size:12px;font-weight:700;color:#374151;margin-bottom:8px;text-transform:uppercase;letter-spacing:0.05em;">Tools</div>
<div style="display:flex;flex-wrap:wrap;gap:5px;">
<span style="background:#fef3c7;color:#78350f;padding:2px 8px;border-radius:4px;font-size:12px;font-weight:600;">Docker</span>
<span style="background:#fef3c7;color:#78350f;padding:2px 8px;border-radius:4px;font-size:12px;font-weight:600;">Git</span>
<span style="background:#fef3c7;color:#78350f;padding:2px 8px;border-radius:4px;font-size:12px;font-weight:600;">Slurm</span>
<span style="background:#fef3c7;color:#78350f;padding:2px 8px;border-radius:4px;font-size:12px;font-weight:600;">LaTeX</span>
<span style="background:#fef3c7;color:#78350f;padding:2px 8px;border-radius:4px;font-size:12px;font-weight:600;">VS Code</span>
</div>
</div>

<div style="background:#f9fafb;border:1px solid #e5e7eb;border-radius:8px;padding:12px 16px;">
<div style="font-size:12px;font-weight:700;color:#374151;margin-bottom:8px;text-transform:uppercase;letter-spacing:0.05em;">CAD / Simulation</div>
<div style="display:flex;flex-wrap:wrap;gap:5px;">
<span style="background:#fee2e2;color:#7f1d1d;padding:2px 8px;border-radius:4px;font-size:12px;font-weight:600;">Fusion 360</span>
<span style="background:#fee2e2;color:#7f1d1d;padding:2px 8px;border-radius:4px;font-size:12px;font-weight:600;">SolidWorks</span>
<span style="background:#fee2e2;color:#7f1d1d;padding:2px 8px;border-radius:4px;font-size:12px;font-weight:600;">ANSYS</span>
<span style="background:#fee2e2;color:#7f1d1d;padding:2px 8px;border-radius:4px;font-size:12px;font-weight:600;">COMSOL</span>
</div>
</div>

</div>


# Services and Responsibilities
<span class='anchor' id='services'></span>

<div style="margin:16px 0;">

<div style="font-size:13px;font-weight:700;color:#374151;margin-bottom:8px;">Academic &amp; Mentorship</div>
<div style="display:flex;flex-direction:column;gap:6px;">
<div style="display:flex;align-items:baseline;gap:12px;">
<span style="font-size:12px;font-weight:700;color:#9ca3af;min-width:34px;">2023</span>
<span style="font-size:13px;color:#374151;">Graduate Teaching Assistant, Field and Service Robotics (IIT Madras). Evaluated ROS and CoppeliaSim assignments.</span>
</div>
<div style="display:flex;align-items:baseline;gap:12px;">
<span style="font-size:12px;font-weight:700;color:#9ca3af;min-width:34px;">2025</span>
<span style="font-size:13px;color:#374151;">Student Buddy, THS International Winter Reception (KTH). Onboarded international students.</span>
</div>
</div>

<div style="font-size:13px;font-weight:700;color:#374151;margin:16px 0 8px 0;">Leadership</div>
<div style="display:flex;flex-direction:column;gap:6px;">
<div style="display:flex;align-items:baseline;gap:12px;">
<span style="font-size:12px;font-weight:700;color:#9ca3af;min-width:60px;">2021–2022</span>
<span style="font-size:13px;color:#374151;"><strong>Head of Industrial &amp; Public Relations</strong>, Dept. of Engineering Design, IIT Madras. Co-Led the placement &amp; internship processes for first hybrid recruitment framework.</span>
</div>
<div style="display:flex;align-items:baseline;gap:12px;">
<span style="font-size:12px;font-weight:700;color:#9ca3af;min-width:60px;">2020–2021</span>
<span style="font-size:13px;color:#374151;"><strong>Strategist</strong>, Computer Vision &amp; Intelligence Group, IIT Madras. Co-organized DL Summer School (500+); co-mentored student projects.</span>
</div>
<div style="display:flex;align-items:baseline;gap:12px;">
<span style="font-size:12px;font-weight:700;color:#9ca3af;min-width:60px;">2020–2021</span>
<span style="font-size:13px;color:#374151;"><strong>Associate Manager</strong>, Entrepreneurship Cell (E-Cell), IIT Madras. Organized Summer Internfair (40 startups), Elevate (150 startups), and Annual E-Summit.</span>
</div>
<div style="display:flex;align-items:baseline;gap:12px;">
<span style="font-size:12px;font-weight:700;color:#9ca3af;min-width:60px;">2021</span>
<span style="font-size:13px;color:#374151;"><strong>ShARE Junior Consultant</strong>, IIT Madras. Selected from 200 applicants; global team of 700 across 15 nations; led 'Mobility' module.</span>
</div>
</div>

</div>


# Education
<span class='anchor' id='educations'></span>
  08/2024 - 06/2026

  Master of Science in Systems, Control and Robotics (GPA 4.62/5.0)

  KTH Royal Institute of Technology, Sweden


  <hr style="border: none; border-top: 1px solid #e5e7eb; margin: 12px 0;">


  08/2019 - 07/2024

  Dual Degree (B.Tech in Engineering Design and M.Tech in Robotics)

  Indian Institute of Technology Madras, India
