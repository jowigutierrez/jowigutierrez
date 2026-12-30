**English** · [Español](README.es.md)

# Jowi Gutierrez

**Applied AI and automation, backed by hands-on systems experience.**

I build AI agents and automate business workflows. I also deploy and maintain the systems they run on.

Automation & AI Specialist at Global Food Link (Tudela, Spain). Co-founder at Kortem, where three of us build and run our own IT and AI stack.

Corella, Navarra, Spain — [LinkedIn](https://www.linkedin.com/in/jowigutierrez)

## Currently

**Roll Replay**: a Brazilian jiu-jitsu position classifier I trained in PyTorch. From video of two athletes it names the position frame by frame (guard, mount, side control, back, turtle, takedown...; 18 classes). On camera views it never saw in training it scores **test macro-F1 0.7691** (accuracy 0.8244, 43,901 frames, one run with frozen settings). Data: the [Ljubljana BJJ Positions dataset](https://vicos.si/resources/jiujitsu/) (University of Ljubljana, CC BY-NC-SA 4.0). Person detection and pose come from pretrained YOLO11. Next: making it work on real competition video.

## Featured

- **[Hadamard records](https://github.com/jowigutierrez/hadamard-records)**: three maximal-determinant world records in one day (81×81 +13.46%, 109×109 +2.38%, 117×117 +0.59%), directing AI agents. Accepted in [Leaps in Bounds](http://leapsinbounds.org/families/hadamard-maxdet/) after exact verification and review, with an exact check in seconds.
- **[Roll Replay](https://github.com/jowigutierrez/roll-replay)**: BJJ position classifier: a temporal pose network trained from scratch and a fine-tuned EfficientNet-B0, fused and smoothed with an HMM. Test macro-F1 0.7691 over 18 classes. Code, tests and Docker on GitHub; [weights on Hugging Face](https://huggingface.co/jowigutierrez/bjj-position-classifier). It started as an athlete tracker on pretrained YOLO11.
- **[VPS as code](https://github.com/jowigutierrez/vps-as-code)**: a company's whole server estate in Git: single public entry point, pinned versions, monitored, backed up, rebuildable.
- **[Internal CRM and ERP](https://github.com/jowigutierrez/internal-crm-erp)**: CRM and ERP for a three-founder company, deployed on its own server: Next.js and Postgres, closed sign-up, email-link access, CI-gated merges.
- **[Offline POS](https://github.com/jowigutierrez/offline-pos-case-study)**: an offline point-of-sale for a small shop, with a local AI that turns product photos into catalogue photos.
- **[nbus-telegram-bot](https://github.com/jowigutierrez/nbus-telegram-bot)**: async Playwright and Telegram bot in Docker that books a recurring bus ticket in seconds.
- **[Kortem Chat](https://github.com/jowigutierrez/kortem-chat-case-study)**: a WhatsApp booking assistant built by a team of three. My part: AI agent design, APIs and product visual identity.

The Kortem code is private and shared, so it is presented as case studies, each with what I built.

## Stack

[![Linux](https://img.shields.io/badge/Linux-000000?logo=linux&logoColor=white)](https://www.linux.org/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)](https://pytorch.org/)
[![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white)](https://opencv.org/)
[![Ultralytics YOLO11](https://img.shields.io/badge/Ultralytics_YOLO11-111F68)](https://docs.ultralytics.com/)
[![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?logo=huggingface&logoColor=black)](https://huggingface.co/jowigutierrez)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Playwright](https://img.shields.io/badge/Playwright-2EAD33?logo=playwright&logoColor=white)](https://playwright.dev/)
[![Azure](https://img.shields.io/badge/Azure-0078D4?logo=microsoftazure&logoColor=white)](https://azure.microsoft.com/)
[![Microsoft 365](https://img.shields.io/badge/Microsoft_365-D83B01?logo=microsoft&logoColor=white)](https://www.microsoft.com/microsoft-365)

Plus: computer vision, networking, backups and LLM agents.
