# ♟️ Registro Automático de Partidas de Xadrez com ESP32-CAM

Sistema embarcado e de visão computacional de baixo custo para digitalização de partidas de xadrez em formato PGN, desenvolvido como projeto de extensão  no curso de **Engenharia de Controle e Automação** do **IFSP — Câmpus Hortolândia**.

Este projeto substitui os 64 sensores magnéticos/RFID por **um único sensor óptico (ESP32-CAM + base MB)** acoplado a um braço articulado e processado em Python (`OpenCV` + `python-chess`).

> **Nota:** O script disponibilizado neste repositório corresponde à **versão base de demonstração (MVP)** desenvolvida para a extensão. Módulos avançados de filtragem de oclusão 3D, controle adaptativo de exposição/ganho e automação completa de torneios encontram-se em desenvolvimento para Trabalho de Conclusão de Curso (TCC).

---

##  Como Executar

1. Instale as dependências em Python 3.10+:
   ```bash
   pip install opencv-python numpy python-chess
