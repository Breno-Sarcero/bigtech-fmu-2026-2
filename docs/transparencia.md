# Transparência: o que é dado, medição, simulação e premissa

Esta proposta é um **protótipo acadêmico**. Não é um sistema implantado e a Bovinu's não endossa nem validou o material.

| Tipo | O que é |
|---|---|
| **Sabemos** (informado pela Bovinu's) | 618 clientes por dia de segunda a sexta, 482 g de consumo médio, R$ 119,90 o quilo, 450 lugares, pico das 11h50 às 13h30, fila da churrasqueira até 4 min (ideal 2,5), 3 de 4 churrasqueiros atendem, câmeras Intelbras e sistema JS Softcom em servidor local |
| **Medimos** (modelo treinado no hackathon, nos vídeos cedidos) | Mesas ocupadas e pessoas em 4 cortes de 2 min. Não é número da empresa e não processamos os vídeos inteiros |
| **Simulamos** (rotulado nas páginas) | Fila, série das cubas, modo simulado das mesas, mix do prato por cor, marcações ilustrativas sobre quadros reais |
| **Assumimos** | Quantas cubas há, integração com o JS Softcom (a casa não sabe se tem API), RTSP/ONVIF nas câmeras, que o modelo funcione fora destas duas câmeras |

## Imagens
- Passos 01 e 03 do site: quadros reais das câmeras com marcações por cima.
- Passos 02 e 04, exemplo de prato e de cuba: **ilustrações geradas por IA**.

## Privacidade
Sem reconhecimento facial. Os rostos dos vídeos já vinham borrados na origem e nenhuma imagem sai do navegador.
