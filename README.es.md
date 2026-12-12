[English](README.md) · **Español**

# Jowi Gutierrez

**IA aplicada y automatización, con experiencia práctica en sistemas.**

Construyo agentes de IA y automatizo procesos de negocio. También despliego y mantengo los sistemas sobre los que funcionan.

Especialista en Automatización e IA en Global Food Link (Tudela, España). Cofundador en Kortem, donde tres personas construimos y operamos nuestro propio stack de IT e IA.

Corella, Navarra, España — [LinkedIn](https://www.linkedin.com/in/jowigutierrez)

## Actualmente

**Roll Replay**: un clasificador de posiciones de jiu-jitsu brasileño que he entrenado en PyTorch. A partir de vídeo de dos atletas nombra la posición fotograma a fotograma (guardia, montada, control lateral, espalda, tortuga, derribo...; 18 clases). En ángulos de cámara que no vio en el entrenamiento logra **macro-F1 de test 0,7691** (acierto 0,8244, 43.901 fotogramas, una sola ejecución con la configuración congelada). Datos: el [dataset BJJ Positions de Liubliana](https://vicos.si/resources/jiujitsu/) (Universidad de Liubliana, CC BY-NC-SA 4.0). La detección de personas y la pose vienen de YOLO11 preentrenado. Siguiente paso: que funcione en vídeo real de competición.

## Destacados

- **[Roll Replay](https://github.com/jowigutierrez/roll-replay)**: clasificador de posiciones de BJJ: una red temporal de pose entrenada desde cero y una EfficientNet-B0 ajustada, fusionadas y suavizadas con un HMM. Macro-F1 de test 0,7691 en 18 clases. Código, tests y Docker en GitHub; [pesos en Hugging Face](https://huggingface.co/jowigutierrez/bjj-position-classifier). Empezó como un tracker de atletas sobre YOLO11 preentrenado.
- **[VPS as code](https://github.com/jowigutierrez/vps-as-code)**: todo el parque de servidores de una empresa en Git: un único punto de entrada público, versiones fijadas, monitorizado, con copias y reconstruible.
- **[CRM y ERP interno](https://github.com/jowigutierrez/internal-crm-erp)**: CRM y ERP para una empresa de tres fundadores, desplegado en su propio servidor: Next.js y Postgres, registro cerrado, acceso por enlace de correo, fusiones protegidas por CI.
- **[Offline POS](https://github.com/jowigutierrez/offline-pos-case-study)**: TPV sin internet para una tienda pequeña, con una IA local que convierte fotos de producto en fotos de catálogo.
- **[nbus-telegram-bot](https://github.com/jowigutierrez/nbus-telegram-bot)**: bot de Telegram con Playwright asíncrono en Docker que reserva un billete de bus recurrente en segundos.
- **[Kortem Chat](https://github.com/jowigutierrez/kortem-chat-case-study)**: asistente de reservas por WhatsApp desarrollado entre tres. Mi parte: diseño del agente de IA, APIs e identidad visual del producto.

El código de Kortem es privado y compartido, así que se presenta como casos de estudio, cada uno con lo que construí yo.

## Stack

[![Linux](https://img.shields.io/badge/Linux-000000?logo=linux&logoColor=white)](https://www.linux.org/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)](https://pytorch.org/)
[![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white)](https://opencv.org/)
[![Ultralytics YOLO11](https://img.shields.io/badge/Ultralytics_YOLO11-111F68)](https://docs.ultralytics.com/)
[![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?logo=huggingface&logoColor=black)](https://huggingface.co/jowigutierrez)
[![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)](https://streamlit.io/)
[![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Playwright](https://img.shields.io/badge/Playwright-2EAD33?logo=playwright&logoColor=white)](https://playwright.dev/)
[![Azure](https://img.shields.io/badge/Azure-0078D4?logo=microsoftazure&logoColor=white)](https://azure.microsoft.com/)
[![Microsoft 365](https://img.shields.io/badge/Microsoft_365-D83B01?logo=microsoft&logoColor=white)](https://www.microsoft.com/microsoft-365)

Además: visión por computador, redes, copias de seguridad y agentes LLM.
