# Vendo o invisível

Projeto da equipe **BIG Tech** (**B**reno, **I**gor e **G**iovanna) no **Hackathon Tech FMU 2026.2**, para a Bovinu's Grill & Beer – Augusta (buffet por quilo).

🥉 **3º lugar no Hackathon Tech FMU 2026.2.**

> A casa já tem câmeras e um sistema de caixa, mas o salão não vira dado. Propomos **medir primeiro, decidir depois**, usando o que já existe.

| | |
|---|---|
| 🌐 **Site com as demos** | https://breno-sarcero.github.io/bigtech-fmu-2026-2/ |
| 🎬 **Vídeo (1 min 48 s)** | https://breno-sarcero.github.io/bigtech-fmu-2026-2/video/ |
| 📑 **Slides (5)** | [PDF (abre no GitHub)](slides/apresentacao.pdf) · [PPTX (baixa o arquivo)](slides/apresentacao.pptx) |
| 📋 **Plano de instalação, rotas e custo** | [`docs/instalacao.md`](docs/instalacao.md) |

[![Assistir ao vídeo (1 min 48 s)](video/capa.png)](https://breno-sarcero.github.io/bigtech-fmu-2026-2/video/)

*Clique na imagem para assistir ao vídeo.*

## 🥉 3º lugar

![Foto no dia da apresentação](fotos/equipe.jpeg)

| | |
|---|---|
| ![Participantes do Hackathon Tech FMU 2026.2](fotos/turma.jpeg) | ![Divulgação do Hackathon pela FMU Tech](fotos/divulgacao-fmu.jpeg) |
| Participantes do hackathon | Divulgação do evento (FMU Tech, design de Hercules Ramos) |

## O problema e a nossa resposta

| Dor da empresa | Resposta proposta |
|---|---|
| **Mix do prato:** o sistema sabe o peso, não o que está no prato | Câmera sobre cada balança; um modelo de IA analisa a foto junto com o peso |
| **Filas e tempo:** fila da churrasqueira até 4 min (ideal 2,5) e mesa esperando no pico | Simulação do pico com os números da casa e relógio por mesa com aviso ao metre |
| **Limpeza do salão:** mesa suja trava a próxima família | Modelo separa mesa em uso de mesa livre; alerta de limpeza |
| **Qualidade da comida:** falta dado de qual item acaba e quando | Câmera no buffet vê o nível de cada cuba e avisa a reposição |

O atendimento continua humano: a IA só avisa. Pagamento, cozinha, compras e estoque não são tocados.

![Como funciona](docs/arquitetura.svg)

## O que o protótipo faz

Tudo roda no navegador, sem enviar imagem a servidor.

- **Mesas:** duas câmeras reais da Bovinu's, modo simulado e envio de vídeo próprio.
- **Medido:** mesas ocupadas e pessoas em 4 cortes de 2 min (pico e fora do pico).
- **Fila e lotação:** simulação com os números da casa (618 clientes/dia, 450 lugares).
- **Mix do prato:** separação por cor sobre a foto, com peso e preço do quilo. Na proposta, o modelo de IA substitui a cor.
- **Cubas:** nível por cuba e série simulada de reposições.

Protótipo acadêmico: não é um sistema implantado. Veja o que é dado real, medição, simulação e premissa em [`docs/transparencia.md`](docs/transparencia.md).

## Capturas de tela do protótipo

Cinco telas do que criamos (site com as demos rodando no navegador). É um protótipo acadêmico, não um sistema implantado.

| | |
|---|---|
| ![Mesas com câmera real](prints/1-mesas-camera-real.png) | ![Medido nos cortes reais](prints/2-medido-nos-cortes-reais.png) |
| ![Fila e lotação](prints/3-fila-e-lotacao.png) | ![Mix do prato](prints/4-mix-do-prato.png) |
| ![Cubas do buffet](prints/5-cubas-do-buffet.png) | |

## Rodar na sua máquina (opcional)

Não precisa instalar nada para ver o projeto: abra o site online em https://breno-sarcero.github.io/bigtech-fmu-2026-2/site/. Os comandos abaixo são só para quem quiser executar o código localmente.

```bash
python -m http.server 8765          # na raiz do repositório
# abra http://localhost:8765/site/
node site/js/mesas-core.test.js     # testes da lógica (também fila-core e cubas-core)
```

## Estrutura do repositório

```
README.md        esta página: resumo, links e como rodar
site/            o protótipo (HTML, CSS, JS e bibliotecas)
prints/          as 5 capturas de tela do protótipo
fotos/           fotos do evento
video/           vídeo de apresentação (1 min 48 s)
slides/          apresentação de 5 slides, em PDF e PPTX
docs/            documentação (veja abaixo)
ml/              como o modelo do hackathon foi feito
```

**O que tem em `docs/`:** os textos de apoio, para quem quiser ir além do README.
- [`instalacao.md`](docs/instalacao.md): plano para levar a solução à loja (rotas, custo, LGPD, cronograma).
- [`transparencia.md`](docs/transparencia.md): o que é dado da empresa, medição, simulação e premissa.
- [`arquitetura.svg`](docs/arquitetura.svg): diagrama da solução.

## Como o modelo foi feito

No hackathon, um **YOLOv8 nano** (Ultralytics) foi ajustado numa GTX 1650 com quadros dos vídeos cedidos, usando caixas geradas por um YOLOv8l (pseudo-rótulos). Resultado: mAP50 de **0,88** no teste. Esse modelo e o código que dependia dele **não fazem parte desta versão pública**: as demos usam o **COCO-SSD**, que é genérico e erra mais nas câmeras do salão. Os números medidos no site vieram do modelo do hackathon. Detalhes em [`ml/README.md`](ml/README.md).

## Dados e licenças

- Os 4 cortes de vídeo em `site/video/` (2 min cada) vêm do material cedido pela Bovinu's, com rostos já borrados na origem. Os vídeos completos e os quadros de treino não estão aqui.
- Crédito: o modelo treinado no hackathon partiu do **YOLOv8 (Ultralytics, AGPL-3.0)**.
- Bibliotecas: **GSAP e TensorFlow.js com COCO-SSD**, cada uma com sua própria licença. Veja [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

### Autoria e direitos autorais

O projeto **Vendo o Invisível** foi desenvolvido pela equipe **BIG Tech**, no Hackathon Tech FMU 2026.2.

**Desenvolvedores:**
- Breno Santiago Sarcero
- Igor de Souza Silva
- Giovanna Martinez Belasques Gomes

Os materiais originais desenvolvidos pela equipe estão sujeitos à licença proprietária descrita no arquivo [LICENSE](LICENSE).

A cópia, modificação, redistribuição ou utilização comercial desses materiais depende de autorização prévia e por escrito dos respectivos titulares.

**© 2026 BIG Tech. Todos os direitos reservados aos respectivos titulares.**
