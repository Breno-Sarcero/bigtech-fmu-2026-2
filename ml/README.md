# Modelo de mesas e pessoas (hackathon)

No hackathon, treinamos um detector de pessoas com quadros das câmeras cedidas pela Bovinu's:

1. Escolha de quadros dos vídeos (1 a cada 10 s).
2. Caixas de "pessoa" geradas por um YOLOv8l (pseudo-rótulos).
3. Ajuste (fine-tune) de um YOLOv8 nano e exportação para ONNX.
4. Medição de mesas e pessoas nos 4 cortes de 2 min (`site/data/medicao-cortes.json`).

Resultado: mAP50 de 0,88 no teste. É a concordância com o modelo grande, não com a verdade absoluta.

**Crédito:** [YOLOv8, da Ultralytics](https://github.com/ultralytics/ultralytics), licenciado sob AGPL-3.0. O modelo treinado e os scripts que dependiam dele não fazem parte desta versão pública. As demos usam o COCO-SSD (Apache 2.0).

`anotar_passo2.py` desenha as marcações da imagem do passo 02 e não usa o YOLO.
